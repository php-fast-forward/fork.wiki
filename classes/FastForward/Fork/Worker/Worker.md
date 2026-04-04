
Represents a single forked worker process.

This class encapsulates the lifecycle of a worker created via process forking.
It is responsible for:
- Spawning the child process
- Executing the provided callback in the child context
- Capturing output and errors
- Synchronizing state with the master process

Instances of this class MUST be created exclusively by a manager implementation.
Consumers SHOULD NOT instantiate this class directly.

***

* Full name: `\FastForward\Fork\Worker\Worker`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\Fork\Worker\WorkerInterface`](./WorkerInterface)
* This class is a **Final class**

## Methods

### __construct

Initializes the worker and immediately forks the process.

```php
public __construct(\FastForward\Fork\Manager\ForkManagerInterface $manager, \FastForward\Fork\Worker\WorkerState $state, callable $callback, ?\Psr\Log\LoggerInterface $logger = null): mixed
```

The constructor MUST trigger process forking and configure both parent
and child execution contexts accordingly.

**Parameters:**

| Parameter   | Type                                               | Description                                   |
|-------------|----------------------------------------------------|-----------------------------------------------|
| `$manager`  | **\FastForward\Fork\Manager\ForkManagerInterface** | manager responsible for this worker           |
| `$state`    | **\FastForward\Fork\Worker\WorkerState**           | shared mutable state between parent and child |
| `$callback` | **callable**                                       | callback executed in the child process        |
| `$logger`   | **?\Psr\Log\LoggerInterface**                      | logger used for lifecycle events              |

***

### getPid

Returns the process identifier (PID) of this worker.

```php
public getPid(): int
```

**Return Value:**

the worker process identifier

***

### isRunning

Indicates whether this worker is still running.

```php
public isRunning(): bool
```

**Return Value:**

true if the worker is running; otherwise false

***

### getStatus

Returns the raw status reported by the operating system, when available.

```php
public getStatus(): int|null
```

**Return Value:**

the raw process status or null if unavailable

***

### getExitCode

Returns the worker exit code when it exits normally.

```php
public getExitCode(): int|null
```

**Return Value:**

the exit code or null if not applicable

***

### getTerminationSignal

Returns the signal that terminated the worker.

```php
public getTerminationSignal(): \FastForward\Fork\Signal\Signal|null
```

**Return Value:**

the terminating signal or null if not applicable

***

### getOutput

Returns the captured standard output produced by this worker.

```php
public getOutput(): string
```

**Return Value:**

the captured output

***

### getErrorOutput

Returns the captured error output produced by this worker.

```php
public getErrorOutput(): string
```

**Return Value:**

the captured error output

***

### wait

Waits until this worker has finished execution.

```php
public wait(): void
```

This method SHALL block until the worker finishes execution.
It MUST NOT be invoked from within the same worker process.

***

### kill

Sends a signal to this worker.

```php
public kill(\FastForward\Fork\Signal\Signal $signal = \FastForward\Fork\Signal\Signal::Terminate): void
```

This method attempts to send a POSIX signal to the worker process.
If the process no longer exists, the worker SHALL be marked as detached.

**Parameters:**

| Parameter | Type                                | Description                      |
|-----------|-------------------------------------|----------------------------------|
| `$signal` | **\FastForward\Fork\Signal\Signal** | the signal to send to the worker |

***
