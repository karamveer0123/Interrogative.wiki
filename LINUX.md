## Ques. What is Linux?
 Ans:- Linux is a free and open-source Unix-like operating system kernel. It forms the core of many operating systems known as Linux distributions (distros), which include additional software and utilities to create a complete operating system. It is known for its stability, security, and flexibility, making it popular for servers, desktops, and embedded systems.

## Ques. Name the person who developed Linux.
 Ans:- Linux was created by Linus Torvalds. He initially released the Linux kernel in 1991.

## Ques. What is BASH?
 Ans:- BASH stands for Bourne Again SHell. It is a command-line interpreter and scripting language widely used on Linux and Unix systems. It provides a user interface for interacting with the operating system through a command line and allows for script automation.

## Ques. Name the file that is used to automatically mount file systems?
 Ans:- The file used to automatically mount file systems is /etc/fstab. This configuration file contains information about disk partitions and their mount points.

## Ques. Explain top Command ?
 Ans:- The top command provides a real-time view of system processes. It displays a list of processes sorted by CPU usage, memory usage, and other metrics. It also shows system summary information like load average and memory usage. The top command updates its display periodically.

## Ques. What is a Zombie Process?
 Ans:- A zombie process is a defunct process that has completed execution but still has an entry in the process table. This happens because its parent process has not yet read its exit status. Zombie processes do not use system resources but still take up an entry in the process table.

## Ques. What is INODE and Process Id?
 Ans:- An inode (index node) is a data structure on a filesystem that stores information about a file or directory, such as its size, owner, permissions, and location on disk, but not its name.

  A process ID is a unique identifier assigned by the operating system to each process when it is created.

## Ques. Name the first process that is started by the kernel in Linux and what is its process id?
 Ans:- The first process started by the kernel is init (or systemd in modern systems), with a process ID (PID) of 1.

## Ques. Why /etc/resolv.conf and /etc/hosts files are used?
 Ans:- /etc/resolv.conf: This file is used for DNS configuration. It contains the IP addresses of DNS servers that the system queries to resolve domain names to IP addresses.

/etc/hosts: This file maps hostnames to IP addresses. It is used to resolve hostnames before querying DNS servers.

## Ques. What is SSH? How we can connect to a remote server via SSH.
Ans:- SSH (Secure Shell) is a network protocol used to securely access and manage remote systems. To connect to a remote server via SSH, you use the command 'ssh username@hostname', where username is your account on the remote server, and hostname is the server's IP address or Server's Hostname.

## Ques. Which command is used to check the size of file or directory?
Ans:- The du (disk usage) command is used to check the size of directories and files. For example, du -sh filename provides a summary of the file size in a human-readable format.

## Ques. Which command is used to count the number of characters in a file?
Ans:- The wc (word count) command can be used to count characters. For example, wc -m filename counts the number of characters in the file.

## Ques. VIM Editor Modes?
Ans: Normal Mode: Default mode for navigation and manipulation of text.
Insert Mode: For inserting text into the document. Entered by pressing i from normal mode.
Visual Mode: For selecting text. Entered by pressing v from normal mode.
Command-Line Mode: For executing commands. Entered by pressing : from normal mode.