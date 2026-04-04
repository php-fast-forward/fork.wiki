
Defines the contract for a single worker process.

Implementations MUST represent a process created and managed by a fork manager.
A worker SHALL expose its lifecycle state, execution result, and communication
channels (output and error output).

Consumers MAY interact with a worker to observe its execution, wait for its
completion, or send signals to control its lifecycle.

Implementations SHOULD ensure that state access is safe and consistent across
process boundaries.

The key words "MUST", "MUST NOT", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" are to be interpreted as
described in RFC 2119.

***

* Full name: `\FastForward\Fork\Worker\WorkerInterface`

## Methods

### getPid

Returns the process identifier (PID) of this worker.

```php
public getPid(): int
```

The PID MUST uniquely identify the worker process within the operating system.

**Return Value:**

the worker process identifier

***

### isRunning

Indicates whether this worker is still running.

```php
public isRunning(): bool
```

Implementations MUST return true while the worker process is active and
has not yet terminated.

**Return Value:**

true if the worker is running; otherwise false

***

### getStatus

Returns the raw status reported by the operating system, when available.

```php
public getStatus(): int|null
```

Implementations MAY return null if the worker has not yet terminated or if
the status is not available.

**Return Value:**

the raw process status or null if unavailable

***

### getExitCode

Returns the worker exit code when it exits normally.

```php
public getExitCode(): int|null
```

Implementations MUST return a value between 0 and 255 when the worker
terminates normally. If the worker has not exited or was terminated by a
signal, null SHALL be returned.

**Return Value:**

the exit code or null if not applicable

***

### getTerminationSignal

Returns the signal that terminated the worker.

```php
public getTerminationSignal(): \FastForward\Fork\Signal\Signal|null
```

Implementations MUST return the corresponding signal when the worker was
terminated by a signal. If the worker exited normally or has not yet
terminated, null SHALL be returned.

**Return Value:**

the terminating signal or null if not applicable

***

### getOutput

Returns the captured standard output produced by this worker.

```php
public getOutput(): string
```

Implementations MAY return partial output while the worker is still
running. Once the worker has terminated, the returned output SHOULD be
complete.

**Return Value:**

the captured output

***

### getErrorOutput

Returns the captured error output produced by this worker.

```php
public getErrorOutput(): string
```

Implementations MAY return partial error output while the worker is still
running. Once the worker has terminated, the returned output SHOULD be
complete.

**Return Value:**

the captured error output

***

### wait

Waits until this worker has finished execution.

```php
public wait(): void
```

Implementations MUST block the caller until the worker process has
terminated or has been fully reconciled by the manager.

***

### kill

Sends a signal to this worker.

```php
public kill(\FastForward\Fork\Signal\Signal $signal = \FastForward\Fork\Signal\Signal::Terminate): void
```

Implementations MUST attempt to deliver the provided signal to the worker
process. If the worker is no longer running, the implementation MAY ignore
the request.

**Parameters:**

| Parameter | Type                                | Description                      |
|-----------|-------------------------------------|----------------------------------|
| `$signal` | **\FastForward\Fork\Signal\Signal** | the signal to send to the worker |

***
