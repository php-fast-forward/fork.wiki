
Represents invalid argument failures raised by the fork library.

This exception class centralizes all argument validation errors related to
worker management and orchestration.

Implementations throwing this exception MUST ensure that the provided input
violates the expected contract. Consumers of this exception SHOULD treat it
as a programming error and MUST NOT rely on it for normal control flow.

***

* Full name: `\FastForward\Fork\Exception\InvalidArgumentException`
* Parent class: [`InvalidArgumentException`](../../../InvalidArgumentException)
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\Fork\Exception\ForkExceptionInterface`](./ForkExceptionInterface)
* This class is a **Final class**

## Methods

### forNonPositiveWorkerCount

Creates an exception for a non-positive worker count.

```php
public static forNonPositiveWorkerCount(int $workerCount): self
```

The worker count MUST be greater than zero. Any value less than or equal to
zero SHALL be considered invalid and MUST trigger this exception.

* This method is **static**.
**Parameters:**

| Parameter      | Type    | Description                                     |
|----------------|---------|-------------------------------------------------|
| `$workerCount` | **int** | the invalid worker count provided by the caller |

**Return Value:**

a new instance describing the invalid worker count

***

### forForeignWorker

Creates an exception for a worker that is not owned by the manager.

```php
public static forForeignWorker(int $workerPid): self
```

A worker MUST belong to the manager instance that operates on it. If a
foreign worker is detected, this exception SHALL be thrown.

* This method is **static**.
**Parameters:**

| Parameter    | Type    | Description                                  |
|--------------|---------|----------------------------------------------|
| `$workerPid` | **int** | the process identifier of the foreign worker |

**Return Value:**

a new instance describing the ownership violation

***

### forForeignWorkerGroup

Creates an exception for a worker group that belongs to another manager.

```php
public static forForeignWorkerGroup(): self
```

Worker groups MUST be associated with the same manager instance. Passing a
group from a different manager SHALL result in this exception.

* This method is **static**.
**Return Value:**

a new instance describing the invalid worker group ownership

***

### forUnsupportedWorkerImplementation

Creates an exception for a worker implementation unsupported by the manager.

```php
public static forUnsupportedWorkerImplementation(string $className): self
```

The manager MAY restrict supported worker implementations. If an unsupported
implementation is provided, this exception MUST be thrown.

* This method is **static**.
**Parameters:**

| Parameter    | Type       | Description                                              |
|--------------|------------|----------------------------------------------------------|
| `$className` | **string** | the fully-qualified class name of the unsupported worker |

**Return Value:**

a new instance describing the unsupported implementation

***
