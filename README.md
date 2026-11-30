# Assignment2OS

<a id="readme-top"></a>

# CSE233 Lab 5: Process Management, Linker and Loader

Operating Systems (CSE233), Alamein International University.  
Assignment 2: *Basic Forks and C Style Development*.

<details>
<summary>Table of Contents</summary>

1. [About The Project](#about-the-project)
2. [Built With](#built-with)
3. [Getting Started](#getting-started)
4. [Usage](#usage)
5. [Project Structure](#project-structure)
6. [License](#license)
7. [Contact](#contact)

</details>

## About The Project

This repository contains the code examples from Lab 5, along with written explanations of each exercise and the roles of the **linker** and the **loader**.

The project covers:

- Creating processes using `fork()` (`process_creation.c`).
- Managing processes using shell commands such as `sleep`, `jobs`, `ps`, and `kill` (`process_commands.sh`).
- Linking two C source files into one executable (`file1.c` and `file2.c`).
- Compiling a simple C program and inspecting its shared-library dependencies using `ldd` (`simple_program.c`).
- Automating compilation using a `Makefile`.

All written answers are available in [`Assignment_answers.md`](Assignment_answers.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Built With

- C
- GCC
- GNU Make
- Bash
- Linux / JSLinux

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

A Linux environment with GCC and GNU Make installed.

On Ubuntu or Debian, install them using:

```sh
sudo apt update
sudo apt install gcc make
```

### Installation

Clone the repository and enter its directory:

```sh
git clone https://github.com/youssifgeorgehalem-maker/Assignment_OS.git
cd Assignment_OS
```

Compile the programs using:

```sh
make
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

The following commands can be used to compile and run the programs:

| Command | Description |
|---|---|
| `make` | Compiles the programs defined in the Makefile. |
| `./process_creation` | Runs the process creation program. |
| `./output_program` | Runs the linker demonstration. |
| `./simple_program` | Runs the simple C program. |
| `./process_commands.sh` | Runs the shell commands demonstration for process management. |
| `ldd simple_program` | Displays the shared-library dependencies of the program. |

### Example Output

Running `./output_program`:

```text
Hello from file1!
```

Running `./process_creation` displays messages from the parent and child processes, including their process IDs.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Structure

```text
Assignment_OS/
├── Assignment_answers.md  # Written answers and explanations
├── LICENSE                # MIT License
├── Makefile               # Automates program compilation
├── README.md              # Project documentation
├── file1.c                # Exercise 5: Defines hello()
├── file2.c                # Exercise 5: Calls hello()
├── process_commands.sh    # Exercises 2-4: Process management
├── process_creation.c     # Exercise 1: Process creation using fork()
└── simple_program.c       # Exercise 6: Simple program and library inspection
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

**Youssef George**

GitHub: [youssifgeorgehalem-maker](https://github.com/youssifgeorgehalem-maker)

Project Link: [Assignment_OS](https://github.com/youssifgeorgehalem-maker/Assignment_OS)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
