# REFramework detailed process flowchart

This document explains the default REFramework behavior implemented in this repository. It is based on the actual workflows in this project, not on a generic internet diagram.

Primary sources:

- `Main.xaml`
- `Framework/GetTransactionData.xaml`
- `Framework/SetTransactionStatus.xaml`
- `Framework/RetryCurrentTransaction.xaml`
- `Framework/InitAllSettings.xaml`
- `Documentation/REFramework Documentation-EN.pdf`

> Note
> The default template in this repository uses `QueueItem` as the transaction type. If you switch to Excel rows, API payloads, database records, or another custom type, the same state-machine structure still applies, but `GetTransactionData.xaml` and `SetTransactionStatus.xaml` must be customized.

## 1. Main REFramework state machine

```mermaid
flowchart TD
    Start([Start]) --> Init["Initialization state"]

    Init --> InitA["Set SystemException = Nothing"]
    InitA --> InitB{"Config is Nothing?"}

    InitB -- Yes --> FirstRun["First run only:<br/>- InitAllSettings<br/>- Override queue name/folder from input args if passed<br/>- KillAllProcesses<br/>- Add logF_BusinessProcessName"]
    InitB -- No --> MaxSE

    FirstRun --> MaxSE{"MaxConsecutiveSystemExceptions > 0<br/>and ConsecutiveSystemExceptions >= limit?"}
    FirstRun -. exception .-> InitFail["Initialization exception captured<br/>in SystemException"]

    MaxSE -- Yes --> TooManySE["Throw consecutive-system-exception error"]
    MaxSE -- No --> InitApps["Invoke InitAllApplications.xaml"]
    InitApps -. exception .-> InitFail

    InitFail --> EndState["End Process state"]
    TooManySE --> EndState

    InitApps --> GetState["Get Transaction Data state"]

    GetState --> StopCheck{"Stop requested<br/>from Orchestrator?"}
    StopCheck -- Yes --> StopEnd["Set TransactionItem = Nothing"]
    StopCheck -- No --> GetTxn["Invoke GetTransactionData.xaml"]

    GetTxn --> GetRetry["Retry GetQueueItem using<br/>RetryNumberGetTransactionItem"]
    GetRetry -. exception .-> GetFail["Log fatal error and set<br/>TransactionItem = Nothing"]
    GetRetry --> HasTxn{"TransactionItem returned?"}

    StopEnd --> EndState
    GetFail --> EndState
    HasTxn -- No --> EndState
    HasTxn -- Yes --> TxnInfo["Set TransactionID / Field1 / Field2<br/>for logging"]

    TxnInfo --> ProcessState["Process Transaction state"]

    ProcessState --> ClearBRE["Set BusinessException = Nothing"]
    ClearBRE --> ProcessXaml["Invoke Process.xaml"]

    ProcessXaml --> SuccessPath["SetTransactionStatus.xaml<br/>(Success path)"]
    ProcessXaml -. BusinessRuleException .-> BREPath["SetTransactionStatus.xaml<br/>(Business Exception path)"]
    ProcessXaml -. System.Exception .-> SEPath["SetTransactionStatus.xaml<br/>(System Exception path)"]

    SuccessPath --> GetState
    BREPath --> GetState
    SEPath --> Init

    EndState --> EndApps["Invoke CloseAllApplications.xaml<br/>Fallback: KillAllProcesses.xaml"]
    EndApps --> FaultDecision{"SystemException exists<br/>and ShouldMarkJobAsFaulted = True?"}
    FaultDecision -- Yes --> FaultJob["Terminate workflow / mark job faulted"]
    FaultDecision -- No --> Finish([Finished])
    FaultJob --> Finish
```

## 2. Detailed transaction-result and retry flow

This is the part people usually want to expand in the standard REFramework diagram: Success vs BE vs SE, when `SetTransactionStatus` is used, and how retries are decided.

```mermaid
flowchart TD
    Result{"Result of Process.xaml"}

    Result -- Success --> S0{"TransactionItem is a QueueItem?"}
    Result -- BusinessRuleException --> B0{"TransactionItem is a QueueItem?"}
    Result -- System.Exception --> E0["Log current ConsecutiveSystemExceptions"]

    S0 -- Yes --> S1["RetryScope around SetTransactionStatus(Successful)<br/>Retries = RetryNumberSetTransactionStatus"]
    S0 -- No --> S2["No default queue-status update activity"]
    S1 --> S3["Log Success"]
    S2 --> S3
    S3 --> ResetOK["TransactionNumber += 1<br/>RetryNumber = 0<br/>ConsecutiveSystemExceptions = 0"]

    B0 -- Yes --> B1["RetryScope around SetTransactionStatus(Failed, Business)<br/>Reason = BusinessException.Message<br/>Retries = RetryNumberSetTransactionStatus"]
    B0 -- No --> B2["No default queue-status update activity"]
    B1 --> B3["Log BusinessException"]
    B2 --> B3
    B3 --> ResetOK

    E0 --> E1["Try TakeScreenshot.xaml<br/>Folder = ExScreenshotsFolderPath"]
    E1 --> E2{"TransactionItem is a QueueItem?"}
    E2 -- Yes --> E3["RetryScope around SetTransactionStatus(Failed, Application)<br/>Reason = exception message + source<br/>Details = screenshot path<br/>Retries = RetryNumberSetTransactionStatus"]
    E2 -- No --> E4["Skip default queue-status update activity"]
    E3 --> E5["RetryNumber = QueueItem.RetryNo"]
    E4 --> E6["Log ApplicationException"]
    E5 --> E6

    E6 --> E7["ConsecutiveSystemExceptions += 1"]
    E7 --> R0{"MaxRetryNumber > 0<br/>(framework retry enabled)?"}

    R0 -- No --> R1["No framework retry<br/>TransactionNumber += 1"]
    R0 -- Yes --> R2{"RetryNumber >= MaxRetryNumber?"}

    R2 -- Yes --> R3["Max retries reached<br/>RetryNumber = 0<br/>TransactionNumber += 1"]
    R2 -- No --> R4{"QueueItem retry path?"}

    R4 -- Yes --> R5["Queue retry path in workflow logic<br/>TransactionNumber += 1"]
    R4 -- No --> R6["Local retry<br/>RetryNumber += 1<br/>TransactionNumber unchanged"]

    R1 --> Recover["CloseAllApplications<br/>Fallback: KillAllProcesses"]
    R3 --> Recover
    R5 --> Recover
    R6 --> Recover

    Recover --> BackInit["Return to Initialization"]
    ResetOK --> NextTxn["Go to next transaction"]
```

## 3. What each counter and variable really means

| Item | Initial value | Increased when | Reset when | Important note |
| --- | --- | --- | --- | --- |
| `TransactionNumber` | `1` | Success, Business Exception, no retry, max retries reached, and queue-managed retry path | Never reset during the run | For local retries, it stays on the same number until the retry limit is exhausted. |
| `RetryNumber` | `0` | Local retry path only (`RetryNumber += 1`) | Success, Business Exception, or max retries reached | For queue items, it is overwritten from `QueueItem.RetryNo` instead of being incremented locally. |
| `ConsecutiveSystemExceptions` | `0` | Every System Exception path | Success and Business Exception | It is checked during the next Initialization, not immediately at the Process node. |
| `SystemException` | `Nothing` | Any non-Business exception during Process, or any exception during Initialization | At the start of Initialization | This variable controls Process -> Initialization and Initialization -> End Process transitions. |
| `BusinessException` | `Nothing` | Only when `BusinessRuleException` is thrown in Process | Before each transaction attempt | This variable controls Process -> Get Transaction Data transition. |

## 4. Exact meaning of BE, SE, retry count, and INIT failed

### Success path

- `Process.xaml` completes without throwing.
- `SetTransactionStatus.xaml` runs the Success branch.
- If the transaction source is a `QueueItem`, the framework calls `Set Transaction Status` with `Status = Successful`.
- `TransactionNumber` is incremented.
- `RetryNumber` is reset to `0`.
- `ConsecutiveSystemExceptions` is reset to `0`.
- The framework goes directly to **Get Transaction Data**.

### Business Exception (BE)

- `Process.xaml` throws `BusinessRuleException`.
- The framework treats this as a business/data-rule problem, not an application problem.
- No retry is performed for the current transaction.
- If the transaction source is a `QueueItem`, the framework marks it as:
  - `Status = Failed`
  - `ErrorType = Business`
  - `Reason = BusinessException.Message`
- `TransactionNumber` is incremented.
- `RetryNumber` is reset to `0`.
- `ConsecutiveSystemExceptions` is reset to `0`.
- The framework moves to **Get Transaction Data** for the next item.

### System Exception (SE)

- `Process.xaml` throws any exception that is **not** `BusinessRuleException`.
- The framework:
  1. Logs the current consecutive SE counter.
  2. Tries to take a screenshot.
  3. If the transaction is a `QueueItem`, marks it as:
     - `Status = Failed`
     - `ErrorType = Application`
     - `Reason = exception message/source`
     - `Details = screenshot path` when available
  4. Increments `ConsecutiveSystemExceptions`.
  5. Invokes `RetryCurrentTransaction.xaml`.
  6. Closes applications, with a fallback to killing processes.
  7. Returns to **Initialization**.

### INIT failed

An INIT failure means an exception happened inside the **Initialization** state, for example:

- `InitAllSettings.xaml` failed
- loading one of the Orchestrator assets failed
- `InitAllApplications.xaml` failed
- the framework decided the max consecutive SE limit was reached and threw the configured exception

What happens next:

- the exception is stored in `SystemException`
- the transition goes from **Initialization** to **End Process**
- the framework closes apps or kills processes
- if `SystemException` still exists and `ShouldMarkJobAsFaulted = True`, the job is terminated as faulted

## 5. Retry logic: local retry vs queue retry

### A. Local retry behavior

This is the path used when your transaction is **not** a `QueueItem`.

- `MaxRetryNumber = 0` means **no retry**
- if `RetryNumber < MaxRetryNumber`, then:
  - `RetryNumber += 1`
  - `TransactionNumber` stays the same
  - on the next cycle, `GetTransactionData.xaml` should fetch the same logical item again
- if `RetryNumber >= MaxRetryNumber`, then:
  - max retries are considered reached
  - `RetryNumber` is reset to `0`
  - `TransactionNumber += 1`
  - the framework moves on to the next item

### B. Queue retry behavior

This is the path used when your transaction is a `QueueItem`.

- in the standard template, retry is expected to be managed by Orchestrator
- after a System Exception, `RetryNumber` is set from `QueueItem.RetryNo`
- if retry is still allowed, the framework increments `TransactionNumber` and moves on
- the same business item may return later as an Orchestrator retry item

Important nuance:

- REFramework does **not** locally keep the same `TransactionNumber` for queue retries
- the "same item again" behavior depends on the queue retry configuration in Orchestrator
- the official template guidance is to keep `MaxRetryNumber = 0` when queues are used, so queue retries stay owned by Orchestrator

### How to read `MaxRetryNumber` for local retries

For non-queue/local retries, `MaxRetryNumber` is the number of retries allowed **after the first attempt**.

Example:

- `MaxRetryNumber = 0` -> 1 total attempt
- `MaxRetryNumber = 1` -> up to 2 total attempts
- `MaxRetryNumber = 2` -> up to 3 total attempts

## 6. Max consecutive SE behavior

`ConsecutiveSystemExceptions` is not the same as `RetryNumber`.

- `RetryNumber` is about the current transaction
- `ConsecutiveSystemExceptions` is about how many System Exceptions happened back-to-back across the run

Rules:

- every System Exception increments `ConsecutiveSystemExceptions`
- Success resets it to `0`
- Business Exception also resets it to `0`
- the check happens in **Initialization**
- if `MaxConsecutiveSystemExceptions = 0`, unlimited consecutive SEs are allowed
- if `MaxConsecutiveSystemExceptions > 0` and the current count reaches the limit, Initialization throws an exception and the process ends

## 7. When `SetTransactionStatus` is actually used

The default template only performs the built-in queue status update when `TransactionItem` is a `QueueItem`.

### It is used in these cases

- Success -> mark queue item `Successful`
- Business Exception -> mark queue item `Failed / Business`
- System Exception -> mark queue item `Failed / Application`

### It is also retried

The status update itself is wrapped in `RetryScope`, controlled by:

- `RetryNumberSetTransactionStatus`

So there are two different retry concepts:

1. **retry the business transaction** -> controlled by `MaxRetryNumber`
2. **retry the queue status update call itself** -> controlled by `RetryNumberSetTransactionStatus`

### If you are not using QueueItem

The default template does not automatically write success/failure back to Excel, DataTable, API, or database sources. You must customize `Framework/SetTransactionStatus.xaml` for your own source.

## 8. Config keys that drive the flowchart

| Config key | Used for |
| --- | --- |
| `OrchestratorQueueName` | Which queue `GetTransactionData.xaml` reads from |
| `OrchestratorQueueFolder` | Which folder queue operations target |
| `RetryNumberGetTransactionItem` | Retry count around `GetQueueItem` |
| `RetryNumberSetTransactionStatus` | Retry count around `Set Transaction Status` |
| `MaxRetryNumber` | Business transaction retry policy after System Exception |
| `MaxConsecutiveSystemExceptions` | Stop condition after repeated System Exceptions |
| `ExceptionMessage_ConsecutiveErrors` | Message used when consecutive SE limit is exceeded |
| `ExScreenshotsFolderPath` | Folder used for System Exception screenshots |
| `ShouldMarkJobAsFaulted` | Whether End Process terminates the workflow when `SystemException` exists |
| `LogMessage_*` keys | Message templates used in logs |

## 9. Practical additions to your current diagram

If you want to expand the flowchart you attached, the most useful extra boxes/diamonds to add are:

1. `Stop process requested?`
2. `GetTransactionData failed?`
3. `TransactionItem is QueueItem?`
4. `Take screenshot`
5. `Retry SetTransactionStatus?`
6. `MaxRetryNumber > 0?`
7. `RetryNumber >= MaxRetryNumber?`
8. `Local retry or Orchestrator retry?`
9. `Increment ConsecutiveSystemExceptions`
10. `MaxConsecutiveSystemExceptions exceeded?`
11. `CloseAllApplications failed?`
12. `ShouldMarkJobAsFaulted?`

That set of decision points gives you a "detailed REFramework standard process flowchart" instead of only the usual 4-state template.
