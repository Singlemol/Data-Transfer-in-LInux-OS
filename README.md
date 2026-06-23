# Data-Transfer-in-LInux-OS
A concise C program demonstrating unidirectional Inter-Process Communication (IPC) using native UNIX pipes and process forking.
Unidirectional IPC Pipe in C
A minimalist, high-performance C implementation demonstrating standard Inter-Process Communication (IPC) via anonymous UNIX pipes and process forking.

🚀 Architectural Design
The program splits execution into a concurrent dual-process pipeline using native POSIX system APIs.

[ Child Process (Writer) ] ---> ( write fd[1] ) ---> [ PIPE ] ---> ( read fd[0] ) ---> [ Parent Process (Reader) ]
Child Process: Safely ingests terminal input via fgets() and streams it directly into the write end of the pipeline.

Parent Process: Non-polling, blocks on the read end of the pipeline until new data arrives, then instantly logs it to standard output.

🛠️ Key Architectural Features
Null-Terminator Propagation: Transmits strlen(message) + 1 bytes across the pipe to forward the explicit string boundary (\0), guaranteeing memory safety and preventing garbage string printing.

Leak Prevention: Closes unused duplex endpoints immediately upon forking (fd[0] in child, fd[1] in parent) to adhere to strict systems programming resource constraints and prevent deadlock conditions.

Terminal Line Synchronization: Leverages fflush(stdout) and strcspn parsing to bypass terminal buffer lag and ensure instant UI rendering.

⚙️ Compilation & Execution
This codebase relies on native POSIX headers and requires a UNIX-like environment (Linux, macOS, or WSL).

1. Build
Compile using the GNU Compiler Collection (gcc):

Bash
gcc main.c -o ipc_pipe
2. Run
Execute the binary:

Bash
./ipc_pipe
3. Terminate
To safely exit the operational infinite loop, signal an interrupt by pressing Ctrl + C.
