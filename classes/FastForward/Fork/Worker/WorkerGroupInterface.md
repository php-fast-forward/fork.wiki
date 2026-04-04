
Defines an immutable group of workers.

Implementations MUST represent a read-only collection of workers that were
created by the same manager instance. The group SHALL provide consistent
access, iteration, and batch operations over the underlying workers.

Consumers MAY use this abstraction to coordinate multiple workers as a single
unit without managing them individually.

***

* Full name: `\FastForward\Fork\Worker\WorkerGroupInterface`
* Parent interfaces:
  `Countable`,
  `IteratorAggregate`

## Methods

### getManager

Returns the manager that created this worker group.

```php
public getManager(): \FastForward\Fork\Manager\ForkManagerInterface
```

The returned manager MUST be the same instance responsible for all workers
contained in this group.

**Return Value:**

the manager associated with this group

***

### all

Returns all tracked workers.

```php
public all(): array<int,\FastForward\Fork\Worker\WorkerInterface>
```

The returned array MUST contain all workers belonging to this group and
SHALL be indexed by their process identifiers (PID).

**Return Value:**

all workers in the group

***

### get

Returns a worker by its PID.

```php
public get(int $pid): \FastForward\Fork\Worker\WorkerInterface|null
```

If no worker exists for the given PID, the method MUST return null.

**Parameters:**

| Parameter | Type    | Description                          |
|-----------|---------|--------------------------------------|
| `$pid`    | **int** | the process identifier of the worker |

**Return Value:**

the matching worker or null if not found

***

### wait

Waits until all workers in this group have finished.

```php
public wait(): void
```

Implementations MUST block until all workers have terminated or have been
fully reconciled by the manager.

***

### kill

Sends a signal to all workers in this group.

```php
public kill(\FastForward\Fork\Signal\Signal $signal = \FastForward\Fork\Signal\Signal::Terminate): void
```

Implementations MUST ensure that the signal is delivered only to workers
belonging to this group.

**Parameters:**

| Parameter | Type                                | Description                       |
|-----------|-------------------------------------|-----------------------------------|
| `$signal` | **\FastForward\Fork\Signal\Signal** | the signal to send to each worker |

***

### getRunning

Returns the workers that are currently running.

```php
public getRunning(): array<int,\FastForward\Fork\Worker\WorkerInterface>
```

Implementations MUST return only workers whose execution has not yet
completed.

**Return Value:**

running workers

***

### getStopped

Returns the workers that are no longer running.

```php
public getStopped(): array<int,\FastForward\Fork\Worker\WorkerInterface>
```

Implementations MUST return only workers that have already terminated or
are no longer active.

**Return Value:**

stopped workers

***

### getIterator

Returns an iterator for the tracked workers.

```php
public getIterator(): \Traversable<int,\FastForward\Fork\Worker\WorkerInterface>
```

The iterator MUST provide read-only traversal over the worker collection.

**Return Value:**

iterator over workers

***

### count

Returns the number of tracked workers.

```php
public count(): int
```

**Return Value:**

total number of workers in the group

***
