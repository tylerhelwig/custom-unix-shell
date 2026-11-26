# Tiny Shell (`tsh`)

A lightweight, Unix-like command-line interpreter (shell) written in C that supports process execution, job control, and Unix signal handling.

## Overview

`tsh` (Tiny Shell) evaluates user commands in a standard Read-Eval-Print Loop (REPL). It distinguishes between built-in shell commands and external executable programs, manages foreground and background job states, and properly handles kernel signals to prevent zombie processes and ensure responsive process control.

## Features

* **Process Execution:** Forks child processes and executes external binaries via `execve`. Supports single-quoted arguments as unified strings.
* **Job Control:** Tracks up to 16 concurrent jobs (`MAXJOBS`), assigning each a unique Job ID (`JID`) alongside its Process ID (`PID`).
* **Foreground & Background Execution:** Run commands in the foreground (default) or asynchronously in the background by appending `&` to the command line.
* **Built-in Commands:**
  * `jobs`: Lists all active background and stopped jobs with their JID, PID, state, and command line.
  * `bg <job>`: Restarts a stopped job in the background by sending it a `SIGCONT` signal. Accepts either a PID or `%JID`.
  * `fg <job>`: Moves a background or stopped job into the foreground, resuming it if stopped. Accepts either a PID or `%JID`.
  * `quit`: Terminates the shell cleanly.
* **Signal Handling & Process Groups:**
  * Places each child process in its own process group (`setpgid(0, 0)`) so keyboard signals only affect the intended foreground job group.
  * `SIGINT` (`Ctrl-C`): Forwards the interrupt signal to the current foreground job group.
  * `SIGTSTP` (`Ctrl-Z`): Forwards the stop signal to the current foreground job group, transitioning its state to `Stopped`.
  * `SIGCHLD`: Reaps all terminated or stopped child processes asynchronously using `waitpid` with `WNOHANG | WUNTRACED`.
  * `SIGQUIT`: Provides a clean termination mechanism for automated testing drivers.
* **Race Condition Prevention:** Blocks `SIGCHLD` using `sigprocmask` prior to `fork()` and unblocks it only after the child is safely registered via `addjob()`.

## Getting Started

### Prerequisites

* A Unix-like operating system (Linux, macOS, WSL)
* `gcc` or `clang` compiler

### Compilation

Compile the source file using `gcc`:

```bash
gcc -Wall -O2 -o tsh tsh.c
```

### Usage

Start the shell interactively:

```bash
./tsh
```

#### Command-Line Flags

The shell supports the following startup options:

```bash
./tsh [-hvp]
```

* `-h`: Print the help and usage message.
* `-v`: Enable verbose mode (prints additional diagnostic output when jobs are added).
* `-p`: Suppress the `tsh> ` command prompt (useful for automated test scripts).

#### Example Session

```text
tsh> /bin/sleep 10 &
[1] (14205) /bin/sleep 10 &
tsh> jobs
[1] (14205) Running /bin/sleep 10 &
tsh> fg %1
^Z
Job [1] (14205) stopped by signal 20
tsh> jobs
[1] (14205) Stopped /bin/sleep 10 &
tsh> bg %1
[1] (14205) /bin/sleep 10 &
tsh> quit
```

## Architecture & Key Routines

| Function | Description |
| :--- | :--- |
| `main()` | Parses startup flags, installs signal handlers, initializes the job list, and runs the main command loop. |
| `eval()` | Parses the command line, invokes built-in commands, or forks/executes external programs with `SIGCHLD` blocking. |
| `parseline()` | Tokenizes the input string into an `argv` array, handling single-quoted strings and detecting background `&` flags. |
| `builtin_cmd()` | Identifies and dispatches `quit`, `jobs`, `bg`, and `fg` commands. |
| `do_bgfg()` | Validates PID/`%JID` arguments and transitions jobs between `Stopped`, `BG`, and `FG` states using `SIGCONT`. |
| `waitfg()` | Blocks execution until the specified foreground process finishes or stops. |
| `sigchld_handler()` | Reaps zombie children and updates the job list when child processes exit, terminate, or stop. |
| `sigint_handler()` | Catches `Ctrl-C` and sends `SIGINT` to the foreground process group. |
| `sigtstp_handler()` | Catches `Ctrl-Z` and sends `SIGTSTP` to the foreground process group. |

## Limits & Constants

* **Max Line Length (`MAXLINE`):** 1024 characters
* **Max Arguments (`MAXARGS`):** 128 arguments per command
* **Max Concurrent Jobs (`MAXJOBS`):** 16 jobs
