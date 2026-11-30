# Assignment 2 – Operating Systems

**Name:** Youssef George  
**ID:** 24102669

### 1. Exercise 1: Creating a Process Using fork()

The `fork()` system call is used to create a new process. After calling it, two processes continue executing: the parent process and the child process.

The return value identifies each process:
- **0 :** The child process.
- **Greater than 0 :** The parent process.
- **Less than 0 :** Process creation failed.

The `getpid()` function returns the PID of the current process.

**Code:**

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        printf("This is the child process. PID: %d\n", getpid());
    }
    else if (pid > 0) {
        printf("This is the parent process. PID: %d\n", getpid());
    }
    else {
        printf("Fork failed!\n");
    }

    return 0;
}
```

### 2. Exercise 2 : Starting Processes in the Background

The `&` operator is used to run a process in the background without blocking the terminal.

**Commands:**

```bash
sleep 300 &
jobs
```

The `sleep 300 &` command starts a process that runs for 300 seconds in the background. The `jobs` command displays the background processes started by the current shell.

### 3. Exercise 3 : Stopping a Process

The `ps` command is used to display running processes and find their PIDs. The `kill` command is used to terminate a process.

**Commands:**

```bash
ps aux | grep sleep
kill <PID>
ps aux | grep sleep
```

The first command finds the sleep process and displays its PID. The second command terminates the process using its PID. The last command checks whether the process has stopped.

### 4. Exercise 4: Pausing and Resuming a Process

Linux allows us to pause a running process and resume it later.

**Commands:**

```bash
kill -STOP <PID>
kill -CONT <PID>
```

The `kill -STOP` command temporarily pauses the process without terminating it. The `kill -CONT` command resumes its execution.

### 5. Exercise 5: Role of the Linker

The linker combines different object files and connects function calls with their definitions to create one executable program.

**File 1: file1.c**

```c
#include <stdio.h>

void hello() {
    printf("Hello from file1!\n");
}
```

This file defines the `hello()` function, which prints a message.

**File 2: file2.c**

```c
void hello();

int main() {
    hello();
    return 0;
}
```

This file declares the `hello()` function and calls it from `main()`.

**Compile and run:**

```bash
gcc file1.c file2.c -o output_program
./output_program
```

**Output:**

```text
Hello from file1!
```

The linker connects the function call in `file2.c` with its definition in `file1.c`. To test the linking process, we can modify one of the files, compile again, and run the program to see the changes.

### 6. Exercise 6: Role of the Loader

The loader is responsible for loading an executable program into memory so that the operating system can run it.

**Code:**

```c
#include <stdio.h>

int main() {
    printf("This is a simple program.\n");
    return 0;
}
```

**Compile and run:**

```bash
gcc simple_program.c -o simple_program
./simple_program
```

**Check the shared libraries:**

```bash
ldd simple_program
```

The `ldd` command displays the shared libraries required by the executable. These libraries are made available in memory when the program starts.

### 7. What Is the Job of the Linker?

The linker combines the object code produced by the compiler and connects the functions and variables used between different files.


### 8. What Is the Job of the Loader?

The loader takes the executable file and loads it into memory so the program can run.

It also loads the required shared libraries.
