
Propagates termination-oriented signals to workers managed by the master process.

This handler is intended to provide a default shutdown strategy for signals that
require worker termination or graceful process unwinding.

***

* Full name: `\FastForward\Fork\Signal\DefaultSignalHandler`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\Fork\Signal\SignalHandlerInterface`](./SignalHandlerInterface)
* This class is a **Final class**

## Constants

| Constant          | Visibility | Type                                       | Value                                                                                                                           |
|-------------------|------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `DEFAULT_SIGNALS` | public     | array<int,\FastForward\Fork\Signal\Signal> | [\FastForward\Fork\Signal\Signal::Interrupt, \FastForward\Fork\Signal\Signal::Terminate, \FastForward\Fork\Signal\Signal::Quit] |

## Methods

### __construct

Creates a new default signal handler instance.

```php
public __construct(array<int,\FastForward\Fork\Signal\Signal> $signals = \self::DEFAULT_SIGNALS, bool $waitForWorkers = true, bool $exitOnSignal = true, \FastForward\Fork\Signal\Signal $escalationSignal = \FastForward\Fork\Signal\Signal::Kill): mixed
```

**Parameters:**

| Parameter           | Type                                           | Description                                                          |
|---------------------|------------------------------------------------|----------------------------------------------------------------------|
| `$signals`          | **array<int,\FastForward\Fork\Signal\Signal>** | signals to subscribe to on the manager process                       |
| `$waitForWorkers`   | **bool**                                       | whether the master process should wait for workers after propagation |
| `$exitOnSignal`     | **bool**                                       | whether the master process should exit after handling the signal     |
| `$escalationSignal` | **\FastForward\Fork\Signal\Signal**            | signal used when a second signal interrupts an in-progress shutdown  |

***

### signals

Returns the signals subscribed by this handler.

```php
public signals(): array<int,\FastForward\Fork\Signal\Signal>
```

**Return Value:**

the configured list of subscribed signals

***

### __invoke

Handles a received signal for the current manager context.

```php
public __invoke(\FastForward\Fork\Manager\ForkManagerInterface $manager, \FastForward\Fork\Signal\Signal $signal): void
```

When invoked in the master process, the handler propagates an appropriate
signal to managed workers. If signal handling is already in progress, the
escalation signal is sent instead to accelerate shutdown.

**Parameters:**

| Parameter  | Type                                               | Description                           |
|------------|----------------------------------------------------|---------------------------------------|
| `$manager` | **\FastForward\Fork\Manager\ForkManagerInterface** | the fork manager receiving the signal |
| `$signal`  | **\FastForward\Fork\Signal\Signal**                | the signal that triggered the handler |

***
