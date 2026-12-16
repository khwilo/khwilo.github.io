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

Where the model runs changed after the RFC. The RFC chose a separate Lambda, invoked directly with boto3 instead of through API Gateway because direct invocation is cheaper and has lower latency. It rejected running the model in-process because that ties model releases to the Django deploy cycle.

We shipped the in-process option anyway. Once the on-premises plan firmed up, a Lambda-only design was a dead end: we couldn't guarantee an equivalent in a customer's environment. Running the model as a library inside the Django service was the quickest route to production, and it runs anywhere Django runs. We accepted two costs:

- Model upgrades ship with application deploys.
- The model's memory comes out of the application pod's budget. The benchmark below showed how much this matters.

The RFC's other portable option, a containerised HTTP service, is still available if the model needs to scale independently of the app.

On-demand instead of pre-computed. We also considered running the model automatically after each reconciliation and storing results in a table, so users would never wait. The concern was the growth of that table and its effect on performance. A retention policy that clears matches a set number of days after they are reconciled would address that. For the first release, we chose on-demand: compute only when a user asks, with results always fresh.

## Bounded execution

The call into the matching library runs on its own thread, so the request handler is never blocked indefinitely on the model and can enforce a timeout (`ML_TIMEOUT_SECONDS=50`). When the timeout fires, the user gets a message telling them to narrow the filter to fewer transactions or contact the on-call team, not a generic error.

One limit we accepted: Python can't kill a running thread, so after a timeout the library keeps working until it finishes. In the worst case we measured, that was about 51 seconds of extra CPU and memory use after the user had already been told it failed. Rather than engineer around this, we capped the inputs so this case doesn't come up in normal use.

## Safe operating limits

To set that cap, I benchmarked the full pipeline on two real account pairs at opposite ends:

- Well-spread: about 1,900 source and 1,100 target unreconciled transactions over 17 days, with mostly distinct amounts.
- Concentrated backlog: a single day with about 274,000 source transactions, nearly all unreconciled, against about 32,000 target transactions, with many repeated amounts.

Matching happens in two steps. First, blocking: the library only builds candidate pairs from transactions with the same amount. Then comparison: each candidate pair is scored on amount, date and description. The reduction ratio measures how many potential pairs blocking removes before comparison starts.

| Account pair | Input (source × target) | Pairs scored | ML time | Peak ML memory | Wall time |
| --- | --- | --- | --- | --- | --- |
| Well-spread | 1,938 × 1,062 | 1,014 | **368 ms** | **27 MB** | 12.5 s |
| Backlog | 1,000 × 1,000 | 78,984 | **4.2 s** | **72 MB** | 9.9 s |
| Backlog | 2,000 × 2,000 | 298,171 | 14.1 s | 218 MB | 20.7 s |
| Backlog | 3,000 × 3,000 | 595,146 | 29.9 s | 413 MB | 37.8 s |
| Backlog | 4,500 × 4,500 | 1,284,338 | **50.0 s (timeout)** | **866 MB** | 63.0 s |

What the numbers showed:

- The model was not the bottleneck when data was well spread. Blocking removed **99.95%** of potential pairs, leaving about 1.6 candidates per source transaction. Model memory stayed flat at 25 to 27 MB whatever the input size.
- Repeated amounts weaken blocking. In the backlog case, each source transaction had about 43 candidates. Each time the input doubled, the model took about 3.4 times as long and used about 3 times as much memory.
- Loading the data was the real risk. Athena returned large result sets without trouble, but `dictfetchall` turned every row into a Python dictionary in memory before returning. On a large backlog with no cap, that upfront materialization ate into the pod's memory, and the request timed out before the model even started. Adding a SQL `LIMIT` bounded the row count up front, so memory stayed predictable without changing how results are loaded.
- Wall time came from waiting on queries, not computing. Each run makes five sequential queries. The two Athena fetches take 3 to 5 seconds each and account for nearly all the wall time in the well-spread case.

From this, both Athena fetches now have a `LIMIT` of **1,000** transactions. At that size, even the backlog case finishes the model step in about **4 seconds** using **72 MB**, and the whole request in under **10 seconds**. That stays well inside the gateway timeout and well below the point where memory or the 50-second ML timeout becomes a problem.

Two more changes came out of the benchmark and shipped with the limit:

- The two Athena fetches now run in parallel. They don't depend on each other, so running them at the same time removes one 3 to 5 second wait per call, about half the time spent on Athena.
- When a fetch returns exactly the limit, the API flags the result as truncated. A capped result then isn't mistaken for the full set, and the UI can tell the user there are more transactions to work through.

## Result

Manual reconciliation went from a six-step search per transaction to one click and a review. For each unreconciled transaction, users see how many probable matches were found, and the detail view lists candidates ranked by confidence, with the reasons for each.

In practice, users accept candidates scoring around 60% to 70% when the match reasons support them, for example an exact amount and date with a partial description match. That is the intended outcome: the model narrows the search, and a person still makes the call.

The lesson I took from this project: profile the whole path before blaming the model. The obvious suspect was the ML library. The real limits were how we loaded data into memory and how many queries ran one after another. Benchmarking at both extremes turned "it's sometimes slow" into a concrete operating limit we could explain to users and to the on-call team.
