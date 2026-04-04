
Represents runtime failures raised while spawning, coordinating, or monitoring
worker processes.

This exception type is intended for operational failures that occur during
process management, transport allocation, PID resolution, or wait handling.
Callers MUST treat this exception as an execution-time failure rather than as
an indication of invalid API usage. Library internals SHOULD use this
exception when an operation is valid in principle but cannot be completed in
the current runtime state.

***

* Full name: `\FastForward\Fork\Exception\RuntimeException`
* Parent class: [`RuntimeException`](../../../RuntimeException)
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\Fork\Exception\ForkExceptionInterface`](./ForkExceptionInterface)
* This class is a **Final class**

## Methods

### forUnsupportedForking

Creates an exception for runtimes that cannot support process forking.

```php
public static forUnsupportedForking(): self
```

The current runtime MUST provide the capabilities required for safe worker
process creation. If those capabilities are unavailable, the library SHALL
reject the operation by raising this exception.

* This method is **static**.
**Return Value:**

a new instance describing the unsupported runtime

***

### forUnableToForkWorker

Creates an exception for failed worker fork attempts.

```php
public static forUnableToForkWorker(): self
```

Worker creation MUST succeed before the library can continue process
orchestration. If the underlying fork operation fails, this exception MUST
be thrown to indicate that no valid worker process could be established.

* This method is **static**.
**Return Value:**

a new instance describing the fork failure

***

### forWorkerWaitFailure

Creates an exception for failures while waiting on a specific worker.

```php
public static forWorkerWaitFailure(int $workerPid, string $error): self
```

Waiting on an individual worker SHOULD complete successfully when the
worker is under manager control. If the wait operation fails, the library
SHALL raise this exception with contextual error information.

* This method is **static**.
**Parameters:**

| Parameter    | Type       | Description                                                                 |
|--------------|------------|-----------------------------------------------------------------------------|
| `$workerPid` | **int**    | the process identifier of the worker that could not
be awaited successfully |
| `$error`     | **string** | the low-level error message associated with the wait
failure                |

**Return Value:**

a new instance describing the worker wait failure

***

### forUndetectableProcessIdentifier

Creates an exception for failures while resolving the current PID.

```php
public static forUndetectableProcessIdentifier(): self
```

The library MUST be able to determine the current process identifier to
distinguish master and worker execution contexts correctly. If PID
detection fails, continued execution SHALL NOT be considered reliable.

* This method is **static**.
**Return Value:**

a new instance describing the PID detection failure

***

### forWorkerOutputAllocationFailure

Creates an exception for failures while allocating worker output transport.

```php
public static forWorkerOutputAllocationFailure(): self
```

Worker output transport resources MUST be allocated before output can be
captured or monitored safely. If transport allocation fails, this
exception SHALL indicate that the worker communication channel could not be
prepared.

* This method is **static**.
**Return Value:**

a new instance describing the output transport allocation failure

***

### forWorkersWaitFailure

Creates an exception for failures while waiting on multiple workers.

```php
public static forWorkersWaitFailure(string $error): self
```

Group wait operations SHOULD reconcile all targeted workers in a
predictable manner. If the aggregate wait operation fails, this exception
MUST communicate the underlying error so the caller can handle the runtime
failure explicitly.

* This method is **static**.
**Parameters:**

| Parameter | Type       | Description                                                        |
|-----------|------------|--------------------------------------------------------------------|
| `$error`  | **string** | the low-level error message associated with the group
wait failure |

**Return Value:**

a new instance describing the multi-worker wait failure

***
