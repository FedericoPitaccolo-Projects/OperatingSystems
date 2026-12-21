# OperatingSystems

University project developed during the course of *Sistemi Operativi* (Operating Systems), second year of university. The repository contains a simulation of a ledger of monetary transactions between users, with nodes that process transactions for a fee.

## Repository structure

    OperatingSystems/
    ├── Makefile
    ├── conf#1.conf          Configuration 1
    ├── conf#2.conf          Configuration 2
    ├── conf#3.conf          Configuration 3
    ├── master.c             Master process
    ├── master.h             Shared definitions and declarations
    ├── nodo.c               Node process
    ├── utente.c             User process
    └── Relazione.pdf        Project report (Italian)

## Simulation

The simulation models a ledger (*libro mastro*) of monetary transactions between users. Three kinds of processes take part:

- **Master**: reads the configuration, creates the shared memory, the message queue and the semaphores, spawns the node and user processes, prints the state every second and handles the termination.
- **Users** (`SO_USERS_NUM`): each has an initial budget `SO_BUDGET_INIT` and sends transactions to other users through the nodes.
- **Nodes** (`SO_NODES_NUM`): each has a transaction pool of size `SO_TP_SIZE` and processes transactions in blocks of `SO_BLOCK_SIZE` (of which `SO_BLOCK_SIZE - 1` from users and one reward transaction for the node).

The ledger is a shared array of `SO_REGISTRY_SIZE` blocks, each holding `SO_BLOCK_SIZE` transactions.

### IPC and signals

The project uses the System V IPC facilities and POSIX signals:

- shared memory for the ledger, the active users and nodes, the hop counters and the simulation status;
- a message queue to send transactions from users to nodes and between nodes;
- semaphores to protect the ledger and the friend list;
- `SIGALRM` to print the state every second, `SIGUSR1` to ask the master to create a new node, `SIGUSR2` to make a user generate a transaction.

### Configuration

The runtime parameters are read from a configuration file (`conf#1.conf`, `conf#2.conf`, `conf#3.conf`): number of users and nodes, initial budget, reward percentage, transaction generation and processing times, retry limit, transaction pool size, simulation duration, number of friends and maximum hops. `SO_REGISTRY_SIZE` and `SO_BLOCK_SIZE` are compile-time constants defined in `master.h`.

### Termination

The simulation ends when the simulation time expires, when the ledger is full, or when all user processes have terminated. At the end the master prints a summary: reason of termination, final balance of users and nodes, number of blocks in the ledger, number of transactions still in each node's transaction pool.

## How to build and run

The project is built with `make` and requires a POSIX environment (Linux). The compilation flags are `-std=c89 -pedantic`, as required by the course.

    make
    ./master

`make clean` removes the object files and the executable. The project is not meant to be run out of the box: it depends on System V IPC and POSIX signals, so it must be run on a POSIX system.

## Documentation

`Relazione.pdf` is the project report (Italian): it describes the simulation, the IPC structures, the process life cycles, the configuration and the implementation requirements.

## Notes

This repository is published to show the code, so it is not meant to be run out of the box: object files and the compiled executable were left out on purpose.

## Known limitations and possible improvements

- The configuration file is selected at compile time with a `#define` in `master.c`; reading it from the command line or from an environment variable would be more flexible.
- Some global variables are shared between source files through `master.h`; a more modular design would pass them explicitly.
- The code uses System V IPC, which is older than POSIX IPC (shared memory with `shm_open`, message queues with `mq_open`); a port to POSIX IPC would be more modern.

## Authors

- Federico Pitaccolo
- Alberto Pochettino
