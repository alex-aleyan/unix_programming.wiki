Welcome to the unix_programming wiki!

## Unix Overview
### Examples:
- [ex00: ls command](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex00_ls_command)
- [ex01: cp iostreams](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex01_cp_iostreams)
- [ex02: cp stdio](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex02_cp_stdio)
- [ex03: ps](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex03_ps)
- [ex04: spawn via fork() and exelp()](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex04_spawn_via_fork_n_exelp)
- [ex05: errno](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex05_errno)
- [ex06: user and group id](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex06_user_n_group_id)
- [ex07: ISR signals](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex07_isr_sig)
### Intro
- Directories of Interest:
    - ```/usr/include/dirent.h```
        - ```bits/dirent.h```
            - ```/usr/include/x86_64-linux-gnu/bits```
- Operating Systems (OS) provide **services** for programs.
- Services include:
    - executing a new program.
    - opening a file. 
    - reading a file. 
    - allocating a region of memory.
    - getting the current time of day.
- Operating Systems (OS) - the software (**KERNEL**) that:
    - controls the **hardware resources** of the computer.
    - provides an **environment** under which programs can run.
- The programmer interfaces to the **KERNEL** either:
    - directly via **System Calls**.
    - indirectly via **Library Routines/Functions** which are wrappers to **System Calls**.
- OS consists of the next spaces (highest to lowest):
    - **Applications**
    - **Shell** & **Library Routines**
    - **System Calls**
    - **KERNEL**
- Popular Shells:
    - Bourne Shell /bin/sh
    - Bourne-again shell /bin/bash
    - C Shell /bin/csh
    - Korn Shell /bin/ksh
    - TENEX C Shell /bin/tcsh
- ISO C standard.
### I/O:
- **File Descriptor** (Handle):
    - small non-negative integers that the **KERNEL** uses to identify the files accessed by a process. 
    - Whenever **KERNEL** opens an existing file or creates a new file, the **KERNEL** returns a **File Descriptor**. 
    - The **File Descriptor** is used as a handle when we want to read or write the file (remember everything is a file on Linux OS).
    - shells open three descriptors whenever a new program is run:
        - **stdin** (0). 
        - **stdout** (1).
        - **stderr** (2).
    - Unbuffered IO - provided via ```open()```, ```read()```, ```write()```, ```lseek()```, and ```close()```. 
- Standard IO
    - Using standard I/O relieves us from having to choose optimal buffer sizes such as the ```BUFFSIZE``` constant in [../ex01_cp_iostreams](https://github.com/alex-aleyan/unix_programming/blob/main/00_unix_overview/ex02_cp_stdio/main.c)
### Programs and Processes:
- a **Program** - an executable file residing on a disk in a directory.
- When a **Program** is executed by the user from shell:
    - program is read into memory
    - program in memory is executed by the **KERNEL** as a result of 1 of 7 exec functions (see Section 8.10)
- a **Process/Task** is a running instance of a program.
    - **Process ID** - every process has a unique numeric identifier called the **Process ID**.
    - **Process ID** > 0 (always a non-negative integer).
    - When coding, use ```long``` to store **Process ID** to promote portability (although most process IDs will fit in an ```int```).
- Process Control:
    - three primary functions for process control: 
        - ```fork``` 
        - ```exec```
            - the ```exec``` function has seven variants, but we often refer to them collectively as simply the exec function.
        - ```waitpid``` 
### Threads:
- All threads within a process share the same 
    - **address space**, 
    - **file descriptors**, 
    - **stacks**,
    - **process-related attributes**.
- Each thread executes on its own **stack**, although any thread can access the **stack**s of other **thread**s in the same **process**.
- **Thread**s need to synchronize access to **shared data** among themselves to avoid inconsistencies.
- Like **processes**, **thread**s are identified by **ID**s. 
- **Thread ID**s are local to a process. 
- **Thread ID** from one **process** has no meaning in another **process**.
- **Thread ID**s are used to refer to specific threads as we manipulate the threads within a **process**.
### Error Handling:
- When an **error** occurs, a **negative value is returned**, and the integer **errno** is set to a value that tells why.
- error from open has about 15 possible errno values, such as 
    - file doesn’t exist, 
    - permission problem, and so on.
- **function**s that return a **pointer** to an object return a **null pointer** to indicate an **error**.
- **<errno.h>** defines the symbol **errno** and **constants** for each value that **errno** can assume ().
    - errno constants begins with the character **E** in ```/usr/include/bits/errno.h```
    - the first page of Section 2 of the UNIX system manuals, named intro(2), usually lists all these error constants. For
    - ```/usr/include/errno.h```
        - ```/usr/include/bits/errno.h```
        - ```/usr/include/bits/features.h```
            - ```/usr/include/stdc-predef.h```
            - ```/usr/include/gnu/stubs```
            - ```/usr/include/sys/cdefs.h```
- ```extern int errno;``` - POSIX and ISO C define **errno** as a symbol expanding into a modifiable **lvalue** of type **integer** which can be:
    - an **integer** that contains the **error number**.
    - a **function** that returns a **pointer to the error number**.
- Each thread needs its own local copy of **errno** to prevent one **thread** from interfering with another. Linux supports multithreaded access to errno by defining it as
    ```
    extern int *_ _errno_location(void);
    #define errno (*_ _errno_location())
    ```
- Two golden rules to errno:
    1. value of **errno** is never set to **0** by any of the functions, and none of the constants defined in **<errno.h>** has a value of **0**.
    1. examine errno value only when the return value from a function indicates that an error occurred due to rule 1 above.
- The two functions used to print the error messages:
    - ```char *strerror(int errnum);``` - maps errnum, which is typically the errno value, into an error message string and returns a pointer to the string.
    - ```void perror(const char *msg);``` - produces an error message on the standard error, based on the current value of errno, and returns.
- Example: [../ex05_errno](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex05_errno)
- Error Recovery:
    - The errors defined in <errno.h> can be divided into two categories: 
        - **fatal**
            - has no recovery action
            - print an error message on the user ’s screen, log the error, and exit.
        - **nonfatal** - are temporary, such as a resource shortage, and might not occur when there is less activity on the system.
            - Resource-related nonfatal errors include **EAGAIN**, **ENFILE**, **ENOBUFS**, **ENOLCK**, and **EINTR** (non-fatal when it interrupts a slow system call).
            - recovery action for a resource-related nonfatal error is to delay and retry later (exponential backoff algorithm may be used).
### User ID:
- The **user ID** is a **numeric value** used to identify the **user** to the **system**.
    - ```/etc/passwd``` contains the **user ID**.
    - ```/etc/passwd``` maintains the mapping between login names and user IDs.
    - The numeric **user ID** occupied only 2 bytes (16 bits).
    - The **user ID** is used by **KERNEL** to check for **permissions** to perform certain **operations**.
    - Apple OS disables superuser by default (to enable sudo on IOS, see http://support.apple.com/kb/HT1528)
- Group ID
    - ```/etc/group``` - a group file that maps group names into numeric group IDs.
    - ```/etc/group`` provides the mapping between group names and group IDs.
    - The numeric **group ID** occupied only **2 bytes** (**16 bits**).
- **User ID** and **Group ID** Example: [ex06: user and group id](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex06_user_n_group_id)
### Signals:
- Signals used to notify a process that some condition has occurred. 
   - Example: if a process **divides by zero**, the signal whose name is **SIGFPE** (**Floating-Point Exception**) is sent to the **process**.
- The **3 ways** to handle the signal:
    - **Ignore** - Ignore the signal.
    - **default action** - Let the processor perform the **default action** (terminate the process).
    - **Catch the signal** - provide the processor with a function to call in response to the signal.
- Signal to the process can be generated: 
    - **CTLR+C**
    - **CTRL+\\**
    - by calling **kill()** function from one process to interrupt another process (must be the other of the second process).
- Example of catching **SIGINT**: [ex07: ISR signals](https://github.com/alex-aleyan/unix_programming/tree/main/00_unix_overview/ex07_isr_sig)
### Time Values:
- ```time_t``` (primitive system data type) holds the number of seconds since the Epoch (00:00:00 January 1, 1970, Coordinated Universal Time (UTC). (Older)
- **Process time** (aka **CPU time**) - measures **clock ticks** allocated by **cpu** per **process**.
    - The ```clock_t``` (primitive system data type) holds these time values.
    - ```sysconf()``` can be used to determine the **clock ticks** per second (**cpu frequency**).
- when measuring the execution time of a process, these 3 process parameters are measured:
    - **Clock Time** (a.k.a **Wall Clock Time**) - the amount of time the process takes to run.
    - **User CPU Time** - the CPU time attributed to user instructions.
    - **System CPU Time** - the **CPU time** attributed to the **KERNEL** when it executes on behalf of the process.
- Example: measuring the **Clock time**, **User CPU Time**, and **System CPU Time**: ```[user@host] time -p top```
### System Calls vs Library Functions:
- **System calls** - function which provide an entry point directly into the **KERNEL**
- **System Calls* are written in the C language (older OS used assembly).
- **System Calls* are are used by the programs to request services from the **KERNEL**.
- Each **System Call** has a function of the same name in **The Standard C Library** (provides user with Library Routines which may or may not make the **System Calls**). 
    - The **user process** calls this function, using the **standard C calling sequence**. 
    - This function then invokes the appropriate **kernel service**, using whatever technique is required on the system. 
    - For example, the function may put one or more of the C arguments into general registers and then execute some machine instruction that generates a software interrupt in the kernel.
- The difference between **system calls** and **library functions** - **system calls** usually provide a minimal interface, whereas **library functions** provide more elaborate functionality.
- **Section 2** of the **UNIX Programmer’s Manual** provides documentation for **System Call Interface**.
- Section 3 of the UNIX Programmer's Manual defines the general-purpose library functions available to programmers. 
    - These functions aren't entry points into the kernel, but may invoke one or more of the **KERNEL** system calls. 
    - Examples:
        - the ```printf()``` function may use the ```write()``` **system call** to output a string.
        - the ```strcpy()``` (copy a string) and ```atoi()``` (ASCII to int) functions don’t involve the **KERNEL** at all.
        - The ```malloc()``` function calls ```sbrk()``` **system call **
- RESUME ON PAGE 23 (57 of 1034)