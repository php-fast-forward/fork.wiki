
Implementations of this interface MUST provide the orchestration layer responsible
for spawning, supervising, signaling, and synchronizing worker processes.

Implementations SHOULD ensure predictable lifecycle management and MUST expose
enough behavior to distinguish master and worker execution contexts.

The key words "MUST", "MUST NOT", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "MAY", and "OPTIONAL" in this contract are to be interpreted as
described in RFC 2119.

***

* Full name: `\FastForward\Fork\Manager\ForkManagerInterface`

## Methods

### isSupported

Indicates whether the current runtime supports the library requirements.

```php
public isSupported(): bool
```

Implementations MUST validate the availability of the runtime capabilities
required to manage worker processes correctly. The returned value SHALL
reflect whether the execution environment is suitable for safe operation.

**Return Value:**

true when the runtime environment supports the required process
control features; otherwise, false

***

### fork

Forks one or more workers for the provided callback and returns them as a group.

```php
public fork(callable $workerCallback, int $workerCount = 1): \FastForward\Fork\Worker\WorkerGroupInterface
```

The callback MUST receive the current worker as its first argument.
Implementations MUST create exactly the requested number of workers when the
operation succeeds. If the runtime cannot complete the operation safely,
implementations SHOULD fail explicitly rather than returning a partial and
misleading result.

**Parameters:**

| Parameter         | Type         | Description                                  |
|-------------------|--------------|----------------------------------------------|
| `$workerCallback` | **callable** | callback executed
inside each worker
process |
| `$workerCount`    | **int**      | number of workers to create for the callback |

**Return Value:**

a group representing the workers created for
the provided callback

***

### wait

Waits until all targeted workers finish.

```php
public wait(\FastForward\Fork\Worker\WorkerInterface|\FastForward\Fork\Worker\WorkerGroupInterface $workers): void
```

When no worker or group is provided, implementations MUST wait for every
worker instantiated by this manager. Implementations SHALL block until the
targeted workers have exited or have otherwise been fully reconciled by the
manager lifecycle.

**Parameters:**

| Parameter  | Type                                                                                        | Description                     |
|------------|---------------------------------------------------------------------------------------------|---------------------------------|
| `$workers` | **\FastForward\Fork\Worker\WorkerInterface\|\FastForward\Fork\Worker\WorkerGroupInterface** | Workers and groups
to wait for. |

***

### kill

Sends a signal to all targeted workers.

```php
public kill(\FastForward\Fork\Signal\Signal $signal = \FastForward\Fork\Signal\Signal::Terminate, \FastForward\Fork\Worker\WorkerInterface|\FastForward\Fork\Worker\WorkerGroupInterface $workers): void
```

When no worker or group is provided, implementations MUST signal every
worker instantiated by this manager. Implementations SHOULD ensure that the
signal is delivered only to workers under their own control and MUST NOT
silently target unrelated processes.

**Parameters:**

| Parameter  | Type                                                                                        | Description                            |
|------------|---------------------------------------------------------------------------------------------|----------------------------------------|
| `$signal`  | **\FastForward\Fork\Signal\Signal**                                                         | signal to send to each targeted worker |
| `$workers` | **\FastForward\Fork\Worker\WorkerInterface\|\FastForward\Fork\Worker\WorkerGroupInterface** | Workers and groups
to signal.          |

***

### getMasterPid

Returns the PID of the master process associated with this manager.

```php
public getMasterPid(): int
```

The returned process identifier MUST correspond to the process recognized by
the implementation as the master orchestration context.

**Return Value:**

the process identifier of the master process

***

### isMaster

Indicates whether the current execution context is the master process.

```php
public isMaster(): bool
```

Implementations MUST return true only when the current process matches the
master process associated with the manager instance.

**Return Value:**

true when the current process is the master process; otherwise,
false

***

### isWorker

Indicates whether the current execution context is a worker process.

```php
public isWorker(): bool
```

Implementations SHOULD treat this result as the logical inverse of the
master-process check whenever that model is valid for the implementation.

**Return Value:**

true when the current process is executing as a worker;
otherwise, false

***
