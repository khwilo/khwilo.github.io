---
title: Bringing ML-powered matching into production
label: ML IN PRODUCTION
summary: Putting the data science team's record-linkage model behind one button in reconciliation, and benchmarking the pipeline to find its safe operating limits.
order: 1
draft: false
---

Our data science team had a probabilistic matching model that worked. Reconciliation users had a manual search flow that didn't scale. My job was to connect the two: write the RFC for the integration, lead the backend work, and, once it was running, benchmark the pipeline to find out where it would break.

## The problem

Reconciliation pairs each transaction on one account with its counterpart on another. When automatic matching fails, usually because a matching reference was built incorrectly, a user has to reconcile by hand. The manual flow had six steps per transaction:

1. Open the list of unreconciled transactions on account A
2. Open a transaction's detail view
3. Start manual reconciliation
4. Type in a date range and search criteria (reference, description, amount)
5. Scan the results and pick a match
6. Confirm

With hundreds of unreconciled transactions, that is slow and easy to get wrong.

The data science team's model, built on the open-source `recordlinkage` library, scores candidate pairs on amount, date and description. Reconciliation needed that model behind a single "Find probable matches" button. The button runs across every unreconciled transaction in the current filter and returns ranked candidates, each with a confidence score and the reasons behind it:

```json
{ "confidence_score": 0.92, "match_reasons": ["amount:exact", "date:exact", "description:partial"] }
```

These are suggestions, not automatic reconciliation. The user reviews each candidate and confirms through the existing flow.

## Constraints

- Data in two places. Account metadata lives in Postgres, transaction history in Athena. Each run needs both.
- A user is waiting. The request has to return before the gateway times out, or the user gets a bad gateway error and nothing else.
- Payload size. If the model ran on Lambda, a synchronous invocation caps the payload at 6 MB, which bounds how many transactions one call can carry.
- Team boundaries. Data science owns the model. Backend owns data access and the API.
- Portability. The long-term plan is to run on-premises and in customer clouds, where there may be no Lambda equivalent.

## Integration choices

The model stays stateless. Django fetches both sides of the match (source transactions and candidates within the lookback window), passes them to the model, and gets matches back. The model never touches a database. Data access stays in one place, and the model's contract is two lists in, one dictionary of matches out. This part of the RFC survived unchanged.

Where the model runs changed after the RFC, because the constraints did. The RFC chose a separate Lambda, invoked directly with boto3 instead of through API Gateway because direct invocation is cheaper and has lower latency. It rejected running the model in-process because that ties model releases to the Django deploy cycle and pulls the model's heavy dependencies into the application.

Then the on-premises plan firmed up, and a Lambda-only design became a dead end: we couldn't guarantee an equivalent in a customer's environment. Of the options that run anywhere, in-process was the quickest route to production, so we shipped it and accepted two costs:

- Model upgrades ship with application deploys.
- The model's memory comes out of the application pod's budget. The benchmark below showed how much this matters.

These costs are why the RFC's other portable option, a containerised HTTP service, stays on the table.

Synchronous, not queued. The RFC kept the request synchronous and deferred an asynchronous job with polling: it handles long runs without timeout risk, but adds moving parts. The plan was to add it only if real runs proved too slow. The benchmark below is how we checked, and capping the inputs kept the synchronous path well inside its limits, so the queue was never needed.

On-demand instead of pre-computed. We also considered running the model automatically after each reconciliation and storing results in a table, so users would never wait. The RFC weighed this against stale results and compute spent on matches nobody looks at, and the later concern was the growth of that table and its effect on performance. A retention policy that clears matches a set number of days after they are reconciled would address that. For the first release, we chose on-demand: compute only when a user asks, with results always fresh.

## Bounded execution

The call into the matching library runs on its own thread, so the request handler is never blocked indefinitely on the model and can enforce a timeout (`ML_TIMEOUT_SECONDS=50`). When the timeout fires, the user gets a message telling them to narrow the filter to fewer transactions or contact the on-call team, not a generic error.

One limit we accepted: Python can't kill a running thread, so after a timeout the library keeps working until it finishes, using CPU and memory after the user has already been told the request failed. In the worst case we measured, the thread ran for about 51 seconds in total, just past the 50-second timeout. Rather than engineer around this, we capped the inputs so this case doesn't come up in normal use.

## Safe operating limits

To set that cap, I benchmarked the full pipeline on two real account pairs at opposite ends:

- Well-spread: about 1,900 source and 1,100 target unreconciled transactions over 17 days, with mostly distinct amounts.
- Concentrated backlog: a single day with about 274,000 source transactions, nearly all unreconciled, against about 32,000 target transactions, with many repeated amounts.

For each pair, I ran the pipeline at increasing input sizes by capping how many source and target transactions were fed in, and recorded the pairs the model scored, the time the model step took, the peak memory on the application pod, and the wall time of the whole request.

Matching happens in two steps. First, blocking: the library only builds candidate pairs from transactions with the same amount. Then comparison: each candidate pair is scored on amount, date and description.

| Account pair | Input (source × target) | Pairs scored | ML time | Peak memory | Wall time |
| --- | --- | --- | --- | --- | --- |
| Well-spread | 500 × 1,062 | 794 | 279 ms | 25 MB | 10.4 s |
| Well-spread | 1,938 × 1,062 | 1,014 | **368 ms** | **27 MB** | 12.5 s |
| Backlog | 500 × 500 | 21,655 | 1.4 s | 33 MB | 6.9 s |
| Backlog | 1,000 × 1,000 | 78,984 | **4.2 s** | **72 MB** | 9.9 s |
| Backlog | 2,000 × 2,000 | 298,171 | 14.1 s | 218 MB | 20.7 s |
| Backlog | 3,000 × 3,000 | 595,146 | 29.9 s | 413 MB | 37.8 s |
| Backlog | 4,500 × 4,500 | 1,284,338 | **50.0 s (timeout)** | **866 MB** | 63.0 s |

### How to read the numbers

Every derived figure below comes from the table with one of four calculations:

- Potential pairs = source × target. Without blocking, the model would compare every source transaction with every target transaction. For the full well-spread run that is 1,938 × 1,062 = 2,058,156 pairs.
- Reduction ratio = 1 − (pairs scored ÷ potential pairs). It measures how much work blocking removed. Well-spread: 1 − (1,014 ÷ 2,058,156) = 0.9995, so blocking removed 99.95% of potential pairs. Backlog at 1,000 × 1,000: 1 − (78,984 ÷ 1,000,000) = 0.921, so it removed only 92%.
- Candidates per source = pairs scored ÷ source transactions. Well-spread at 500 sources: 794 ÷ 500 = 1.6. Backlog at 500 × 500: 21,655 ÷ 500 = 43.
- Growth per doubling = value at 2n ÷ value at n. Backlog from 1,000 × 1,000 to 2,000 × 2,000: ML time 14.1 ÷ 4.2 = 3.4, memory 218 ÷ 72 = 3.0. Doubling both sides quadruples the potential pairs, so anything close to 4 means the cost is growing with the number of pairs.

ML time covers only the model step. Peak memory is how far the application pod's memory spiked during each run, read from the pod's metrics with `kubectl`, so treat it as approximate. Wall time is the whole request: database and Athena queries, network, loading results into Python, and the model.

### What the numbers showed

- The model was not the bottleneck when data was well spread. Blocking removed **99.95%** of potential pairs, and the pair count stayed bounded by the target pool: adding source transactions barely changed it (794 pairs at 500 sources, 1,014 at 1,938). Peak memory stayed flat at 25 to 27 MB whatever the input size.
- Repeated amounts weaken blocking, and the effect grows with the input. Candidates per source transaction rose from about 43 at 500 × 500 to 79 at 1,000 × 1,000 and 149 at 2,000 × 2,000. From 1,000 to 2,000 transactions per side, the model took about 3.4 times as long and used about 3 times as much memory.
- Loading the data was the real risk. Athena returned large result sets without trouble, but `dictfetchall` turned every row into a Python dictionary in memory before returning. On a large backlog with no cap, that upfront materialization ate into the pod's memory, and the request timed out at around 45 seconds before the model even started. Adding a SQL `LIMIT` bounded the row count up front, so memory stayed predictable without changing how results are loaded.
- Wall time came from waiting on queries, not computing. Each run made five sequential queries: two account lookups in Postgres, the source transactions from Athena, the client's lookback window, and the target transactions from Athena. The two Athena fetches take 3 to 5 seconds each and account for nearly all the wall time in the well-spread case. The RFC had flagged "two queries per request" as a risk; the real count was five, run one after another.

From this, both Athena fetches now have a `LIMIT` of **1,000** transactions. At that size, even the backlog case finishes the model step in about **4 seconds** using **72 MB**, and the whole request in under **10 seconds**. That stays well inside the gateway timeout and well below the point where memory or the 50-second ML timeout becomes a problem.

Two more changes came out of the benchmark and shipped with the limit:

- The two Athena fetches now run in parallel. They don't depend on each other, so running them at the same time removes one 3 to 5 second wait per call, about half the time spent on Athena. The lookback query moved ahead of both fetches to make that possible.
- When a fetch returns exactly the limit, the API flags the result as truncated. A capped result then isn't mistaken for the full set, and the UI can tell the user there are more transactions to work through.

## Result

Manual reconciliation went from a six-step search per transaction to one click and a review. For each unreconciled transaction, users see how many probable matches were found, and the detail view lists candidates ranked by confidence, with the reasons for each.

In practice, users accept candidates scoring around 60% to 70% when the match reasons support them, for example an exact amount and date with a partial description match. That is the intended outcome: the model narrows the search, and a person still makes the call.

## What would change the design

My judgment as the lead is that in-process is right for the current limits, not forever. At the 1,000 cap the model step costs about 4 seconds and 72 MB, so moving it into its own service wouldn't buy much yet. A containerised HTTP service starts to pay off when one of these becomes true:

- The data science team grows and needs to release on its own schedule.
- We need to raise the cap, and the model's memory starts competing with the app. At 4,500 × 4,500 the pod's memory spiked by 866 MB.
- A second service needs the same model.
- The models get heavier, for example embeddings or larger feature sets.

A separate service would also fix the zombie thread properly: a worker process can be stopped at the timeout, where a thread can't. It brings its own costs. Every call adds a network hop and serializes both transaction lists, and every on-premises customer gets a second service to deploy, monitor and upgrade. Matching is CPU-bound, so the service would need process-based workers; asynchronous request handling on its own wouldn't help.

What it wouldn't fix is performance. The benchmark's limits were data loading and weak blocking, and both stay the same wherever the model runs. The bigger wins are elsewhere:

- Tighter blocking. Blocking on amount and a date window, or using sorted-neighbourhood indexing, cuts the candidates per source directly. In the backlog case those grew from about 43 to 285 as the input grew.
- Streaming rows instead of `dictfetchall`. Reading the cursor in chunks keeps loading memory flat, even above the cap.
- An asynchronous job for large backlogs. This is the RFC's deferred option, for when users genuinely need more than 1,000 transactions at once.

The lesson I took from this project: profile the whole path before blaming the model. The obvious suspect was the ML library. The real limits were how we loaded data into memory and how many queries ran one after another. Benchmarking at both extremes turned "it's sometimes slow" into a concrete operating limit we could explain to users and to the on-call team.
