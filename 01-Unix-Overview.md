Welcome to the unix_programming wiki!

### Unix Overview
- Operating Systems (OS) provide **services** for programs.
- Services include:
    - executing a new program.
    - opening a file. 
    - reading a file. 
    - allocating a region of memory.
    - getting the current time of day.
- Operating Systems (OS) - the software (**kernel**) that:
    - controls the **hardware resources** of the computer.
    - provides an environment under which programs can run.
- The programmer interfaces to the **KERNEL** either:
    - directly via **System Calls**.
    - indirectly via **Library Routines/Functions** which are wrappers to **System Calls**.
- OS consists of the next spaces (highest to lowest):
    - **Applications**
    - **Shell** & **Library Routines**
    - **System Calls**
    - **KERNEL**