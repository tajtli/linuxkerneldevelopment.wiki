# Architecture

> The Linux kernel is an open source monolithic Unix-like computer operating system kernel. The Linux family of operating systems is based on this kernel and deployed on both traditional computer systems such as personal computers and servers, usually in the form of Linux distributions,[9] and on various embedded devices such as routers, wireless access points, PBXes, set-top boxes, FTA receivers, smart TVs, PVRs, and NAS appliances. [Wikipedia](https://en.wikipedia.org/wiki/Linux_kernel)

Resources

- [Anatomy of the Linux kernel](https://www.ibm.com/developerworks/library/l-linux-kernel/index.html)
- [Linux Inside](https://0xax.gitbooks.io/linux-insides/content/index.html)
- [Linux Kernel Map](https://makelinux.github.io/kernel/map/)

## User Space

Locate the Glibc source code within the Linux source or its standalone repository. Identify key functions like malloc, printf, and fopen. Compare their implementations with their corresponding man pages.

```sh
$ git grep glibc
```

## Kernel Space

1. System Call Interface: Trace the implementation of a system call like `read()` or `write()`. Start from the syscall interface and follow the path down to the actual function in the kernel.
2. Process Management and Scheduling: Investigate the process scheduler in `linux/kernel/sched.c`.
3. Look into the VFS code in `linux/fs/`. Choose a specific file system (e.g., Ext3) and trace how a file read operation is handled starting from the system call.
4. Select a type of device driver (Character, Block, or Network). Find the relevant code in `linux/drivers`. Understand how the Linux kernel communicates with hardware, for instance, how a network packet is received and processed.
5. Study the memory management subsystem in `linux/mm/`. Focus on page allocation and the swap mechanism. You can also look into how kernel handles virtual memory.
6. Dive into `linux/net/` and explore how the kernel handles TCP/IP protocols. You could trace the journey of a network packet from arrival to processing.
7. Compare the implementation of a specific functionality, like interrupt handling, in two different architectures (e.g., x86 vs ARM) found in `linux/arch/`.
