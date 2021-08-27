Welcome to the unix_programming wiki!

## Unix Overview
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
    - Using standard I/O relieves us from having to choose optimal buffer sizes such as the ```BUFFSIZE``` constant in [ex01](https://github.com/alex-aleyan/unix_programming/blob/main/00_unix_overview/ex02_cp_stdio/main.c)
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

RESUME FROM PAGE 12 (46/1034) BY ADDING MORE COMMENTS TO EX04 MAIN.C FILE