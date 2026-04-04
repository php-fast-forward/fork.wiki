
This is an automatically generated documentation for **A process manager for PHP that allows you to run multiple processes in parallel using the fork system call.**.

## Namespaces

### \FastForward\Fork\Exception

#### Classes

| Class                                                                                       | Description                                                                                      |
|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [`InvalidArgumentException`](./classes/FastForward/Fork/Exception/InvalidArgumentException) | Represents invalid argument failures raised by the fork library.                                 |
| [`LogicException`](./classes/FastForward/Fork/Exception/LogicException)                     | Represents logical contract violations detected during worker orchestration.                     |
| [`RuntimeException`](./classes/FastForward/Fork/Exception/RuntimeException)                 | Represents runtime failures raised while spawning, coordinating, or monitoring
worker processes. |

#### Interfaces

| Interface                                                                               | Description                                                                 |
|-----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [`ForkExceptionInterface`](./classes/FastForward/Fork/Exception/ForkExceptionInterface) | Represents the base contract for all exceptions thrown by the fork library. |

### \FastForward\Fork\Manager

#### Classes

| Class                                                           | Description                                                          |
|-----------------------------------------------------------------|----------------------------------------------------------------------|
| [`ForkManager`](./classes/FastForward/Fork/Manager/ForkManager) | Coordinates the lifecycle of worker processes using process forking. |

#### Interfaces

| Interface                                                                         | Description                                                                                                                                                  |
|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`ForkManagerInterface`](./classes/FastForward/Fork/Manager/ForkManagerInterface) | Implementations of this interface MUST provide the orchestration layer responsible
for spawning, supervising, signaling, and synchronizing worker processes. |

### \FastForward\Fork\Signal

#### Classes

| Class                                                                            | Description                                                                       |
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [`DefaultSignalHandler`](./classes/FastForward/Fork/Signal/DefaultSignalHandler) | Propagates termination-oriented signals to workers managed by the master process. |

#### Interfaces

| Interface                                                                            | Description                                             |
|--------------------------------------------------------------------------------------|---------------------------------------------------------|
| [`SignalHandlerInterface`](./classes/FastForward/Fork/Signal/SignalHandlerInterface) | Defines the contract for manager-owned signal handlers. |

### \FastForward\Fork\Worker

#### Classes

| Class                                                          | Description                                                                          |
|----------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`Worker`](./classes/FastForward/Fork/Worker/Worker)           | Represents a single forked worker process.                                           |
| [`WorkerGroup`](./classes/FastForward/Fork/Worker/WorkerGroup) | Provides an immutable view over a collection of workers created by the same manager. |

#### Interfaces

| Interface                                                                        | Description                                       |
|----------------------------------------------------------------------------------|---------------------------------------------------|
| [`WorkerGroupInterface`](./classes/FastForward/Fork/Worker/WorkerGroupInterface) | Defines an immutable group of workers.            |
| [`WorkerInterface`](./classes/FastForward/Fork/Worker/WorkerInterface)           | Defines the contract for a single worker process. |
