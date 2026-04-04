
Provides an immutable view over a collection of workers created by the same manager.

This class acts as a value object representing a group of workers and offers
convenience methods for querying and interacting with them collectively.

Instances of this class MUST be treated as immutable. Consumers SHOULD NOT
attempt to modify the internal worker collection after instantiation.

***

* Full name: `\FastForward\Fork\Worker\WorkerGroup`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\Fork\Worker\WorkerGroupInterface`](./WorkerGroupInterface)
* This class is a **Final class**

## Methods

### __construct

Initializes the worker group.

```php
public __construct(\FastForward\Fork\Manager\ForkManagerInterface $manager, \FastForward\Fork\Worker\WorkerInterface $workers): mixed
```

**Parameters:**

| Parameter  | Type                                               | Description                                   |
|------------|----------------------------------------------------|-----------------------------------------------|
| `$manager` | **\FastForward\Fork\Manager\ForkManagerInterface** | manager that created the grouped workers      |
| `$workers` | **\FastForward\Fork\Worker\WorkerInterface**       | Workers exposed through this immutable group. |

***

### getManager

Returns the manager that created this worker group.

```php
public getManager(): \FastForward\Fork\Manager\ForkManagerInterface
```

**Return Value:**

the manager associated with this group

***

### all

Returns all tracked workers.

```php
public all(): array<int,\FastForward\Fork\Worker\WorkerInterface>
```

***

### get

Returns a worker by its PID.

```php
public get(int $pid): \FastForward\Fork\Worker\WorkerInterface|null
```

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

***

### kill

Sends a signal to all workers in this group.

```php
public kill(\FastForward\Fork\Signal\Signal $signal = \FastForward\Fork\Signal\Signal::Terminate): void
```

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

***

### getStopped

Returns the workers that are no longer running.

```php
public getStopped(): array<int,\FastForward\Fork\Worker\WorkerInterface>
```

***

### getIterator

Returns an iterator for the tracked workers.

```php
public getIterator(): \Traversable<int,\FastForward\Fork\Worker\WorkerInterface>
```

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
