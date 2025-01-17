# Linux Kernel Compilation

> Understand the Linux Kernel compilation process.

## Man

> An interface to the on-line reference manuals

```sh
user@workstation:~$ man man
...
MAN(1)                        Manual pager utils                        MAN(1)

NAME
       man - an interface to the on-line reference manuals

SYNOPSIS
       man  [-C  file]  [-d]  [-D]  [--warnings[=warnings]]  [-R encoding] [-L
       locale] [-m system[,...]] [-M path] [-S list]  [-e  extension]  [-i|-I]
...
```

## Uname

> Print system information

Print all information

```sh
$ uname -a
Linux centos-c-48-sfo3-01 5.14.0-325.el9.x86_64 #1 SMP PREEMPT_DYNAMIC Fri Jun 9 19:47:16 UTC 2023 x86_64 x86_64 x86_64 GNU/Linux
```

Print the Kernel Release

```sh
$ uname -r
5.14.0-325.el9.x86_64
```

## Directory /boot

> _This directory contains everything required for the boot process except for configuration files not needed at boot time (the most notable of those being those that belong to the GRUB boot-loader) and the map installer._ [LDP Linux Filesystem Hierarchy /boot](http://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/boot.html)

```sh
$ tree -L 1 /boot/
/boot/
├── config-5.14.0-325.el9.x86_64
├── efi
├── grub2
├── initramfs-5.14.0-325.el9.x86_64.img
├── initramfs-5.14.0-325.el9.x86_64kdump.img
├── loader
├── symvers-5.14.0-325.el9.x86_64.gz -> /lib/modules/5.14.0-325.el9.x86_64/symvers.gz
├── System.map-5.14.0-325.el9.x86_64
└── vmlinuz-5.14.0-325.el9.x86_64
```
### config

> Installed kernel configuration

```sh
$ ls /boot/config-$(uname -r)
/boot/config-5.14.0-325.el9.x86_64
```

```sh
$ file /boot/config-5.14.0-325.el9.x86_64
/boot/config-5.14.0-325.el9.x86_64: Linux make config build file, ASCII text
```

```sh
user@workstation:~/boot$ cat /boot/config-$(uname -r) | less
#
# Automatically generated file; DO NOT EDIT.
# Linux/x86 4.12.13 Kernel Configuration
#
CONFIG_64BIT=y
CONFIG_X86_64=y
CONFIG_X86=y
CONFIG_INSTRUCTION_DECODER=y
CONFIG_OUTPUT_FORMAT="elf64-x86-64"
CONFIG_ARCH_DEFCONFIG="arch/x86/configs/x86_64_defconfig"
CONFIG_LOCKDEP_SUPPORT=y
CONFIG_STACKTRACE_SUPPORT=y
CONFIG_MMU=y
CONFIG_ARCH_MMAP_RND_BITS_MIN=28
CONFIG_ARCH_MMAP_RND_BITS_MAX=32
CONFIG_ARCH_MMAP_RND_COMPAT_BITS_MIN=8
CONFIG_ARCH_MMAP_RND_COMPAT_BITS_MAX=16
CONFIG_NEED_DMA_MAP_STATE=y
CONFIG_NEED_SG_DMA_LENGTH=y
...
```

### initrd

> _In computing, initrd (initial ramdisk) is a scheme for loading a temporary root file system into memory, which may be used as part of the Linux startup process. initrd and initramfs refer to two different methods of achieving this. Both are commonly used to make preparations before the real root file system can be mounted._ [Wikipedia](https://en.wikipedia.org/wiki/Initrd)

```sh
$ ls /boot/initramfs-$(uname -r).img
/boot/initramfs-5.14.0-325.el9.x86_64.img
```

```sh
$ file initrd.img-4.12.0-kali2-amd64
/boot/initramfs-5.14.0-325.el9.x86_64.img: regular file, no read permission
```

```sh
$ mkdir /tmp/temp
$ cd /tmp/temp/
$ cp /boot/initramfs-5.14.0-325.el9.x86_64.img .
$ (cpio -id; zcat | cpio -id) < initrd.img-4.12.0-kali2-amd64
36 blocks
148321 blocks
$ ls
bin  conf  etc	init  initramfs-5.14.0-325.el9.x86_64  kernel  lib  lib64  run  sbin  scripts
```

```sh
$ find . -type f | wc -l
1117
$ find lib/modules/5.14.0-325.el9.x86_64/kernel/ -type f | wc -l
662
$ rm -rf /tmp/temp/
```

### System

> _In Linux, the System.map file is a symbol table used by the kernel. A symbol table is a look-up between symbol names and their addresses in memory. A symbol name may be the name of a variable or the name of a function. The System.map is required when the address of a symbol name, or the symbol name of an address, is needed. It is especially useful for debugging kernel panics and kernel oopses. The kernel does the address-to-name translation itself when CONFIG_KALLSYMS is enabled so that tools like ksymoops are not required._ [Wikipedia](https://en.wikipedia.org/wiki/System.map)

```sh
$ ls /boot/System.map-$(uname -r)
```

```sh
$ file /boot/System.map-$(uname -r)
/boot/System.map-5.14.0-325.el9.x86_64: regular file, no read permission
```

```
$ ls -alh /boot/System.map-$(uname -r)
-rw-r--r-- 1 root root 2.9M Oct  3 01:58 System.map-4.12.0-kali2-amd64
```

```sh
$ cat /boot/System.map-$(uname -r) | less
0000000000000000 D __per_cpu_start
0000000000000000 D irq_stack_union
0000000000000000 A xen_irq_disable_direct_reloc
0000000000000000 A xen_save_fl_direct_reloc
00000000000001c5 A kexec_control_code_size
0000000000004000 d exception_stacks
0000000000009000 D gdt_page
000000000000a000 D espfix_waddr
000000000000a008 D espfix_stack
000000000000a020 D cpu_llc_id
000000000000a040 D cpu_llc_shared_map
000000000000a080 D cpu_core_map
000000000000a0c0 D cpu_sibling_map
000000000000a100 D cpu_info
000000000000a1e8 D cpu_number
000000000000a1f0 D this_cpu_off
000000000000a1f8 D x86_cpu_to_acpiid
000000000000a1fc D x86_cpu_to_apicid
000000000000a1fe D x86_bios_cpu_apicid
000000000000a200 D sched_core_priority
000000000000a240 d cpu_loops_per_jiffy
000000000000a280 d pmc_prev_left
000000000000a480 D cpu_hw_events
000000000000b740 d bts_ctx
000000000000b800 D pqr_state
000000000000b810 d insn_buffer
...
```

```sh
$ cat /proc/kallsyms | less
0000000000000000 A irq_stack_union
0000000000000000 A __per_cpu_start
0000000000004000 A exception_stacks
0000000000009000 A gdt_page
000000000000a000 A espfix_waddr
000000000000a008 A espfix_stack
000000000000a020 A cpu_llc_id
000000000000a040 A cpu_llc_shared_map
000000000000a080 A cpu_core_map
000000000000a0c0 A cpu_sibling_map
000000000000a100 A cpu_info
000000000000a1e8 A cpu_number
000000000000a1f0 A this_cpu_off
000000000000a1f8 A x86_cpu_to_acpiid
000000000000a1fc A x86_cpu_to_apicid
000000000000a1fe A x86_bios_cpu_apicid
000000000000a200 A sched_core_priority
000000000000a240 A cpu_loops_per_jiffy
000000000000a280 A pmc_prev_left
000000000000a480 A cpu_hw_events
000000000000b740 A bts_ctx
000000000000b800 A pqr_state
000000000000b810 A insn_buffer
000000000000b820 A pt_ctx
000000000000b900 A xen_vcpu_info
000000000000b940 A xen_vcpu_id
...
```

```sh
$ cat /boot/System.map-$(uname -r) | grep exception_stacks
0000000000004000 d exception_stacks
$ cat /proc/kallsyms | grep exception_stacks
0000000000004000 A exception_stacks
```

### Vmlinuz

> _On Linux systems, vmlinux is a statically linked executable file that contains the Linux kernel in one of the object file formats supported by Linux, which includes ELF, COFF and a.out. The vmlinux file might be required for kernel debugging, symbol table generation or other operations, but must be made bootable before being used as an operating system kernel by adding a multiboot header, bootsector and setup routines._ [Wikipedia](https://en.wikipedia.org/wiki/Vmlinux)

```sh
$ ls /boot/vmlinuz-$(uname -r)
/boot/vmlinuz-5.14.0-325.el9.x86_64
```

```sh
$ file /boot/vmlinuz-$(uname -r)
/boot/vmlinuz-5.14.0-325.el9.x86_64: Linux kernel x86 boot executable bzImage, version 5.14.0-325.el9.x86_64 (mockbuild@x86-05.stream.rdu2.redhat.com) #1 SMP PREEMPT_DYNAMIC Fri Jun 9 19:47:16 UTC 2023, RO-rootFS, swap_dev 0xB, Normal VGA
```

## Directory /lib

> 
_The /lib directory contains kernel modules and those shared library images (the C programming code library) needed to boot the system and run the commands in the root filesystem._ [LDP Linux Filesystem Hierarchy /lib](http://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/lib.html)

```sh
$ ls -al /lib/modules/
drwxr-xr-x.  3 root root   35 Jun 12  2023 .
dr-xr-xr-x. 37 root root 4096 Feb 23 13:34 ..
drwxr-xr-x.  7 root root 4096 Jun 12  2023 5.14.0-325.el9.x86_64
```

```sh
$ ls -al /lib/modules/5.14.0-325.el9.x86_64
total 22220
drwxr-xr-x.  7 root root     4096 Jun 12  2023 .
drwxr-xr-x.  3 root root       35 Jun 12  2023 ..
lrwxrwxrwx.  1 root root       38 Jun  9  2023 build -> /usr/src/kernels/5.14.0-325.el9.x86_64
-rw-r--r--.  1 root root   216688 Jun  9  2023 config
drwxr-xr-x. 14 root root      156 Jun 12  2023 kernel
-rw-r--r--.  1 root root   859865 Jun 12  2023 modules.alias
-rw-r--r--.  1 root root   818051 Jun 12  2023 modules.alias.bin
-rw-r--r--.  1 root root      461 Jun  9  2023 modules.block
-rw-r--r--.  1 root root     9375 Jun  9  2023 modules.builtin
-rw-r--r--.  1 root root        0 Jun 12  2023 modules.builtin.alias.bin
-rw-r--r--.  1 root root    11797 Jun 12  2023 modules.builtin.bin
-rw-r--r--.  1 root root    74221 Jun  9  2023 modules.builtin.modinfo
-rw-r--r--.  1 root root   287137 Jun 12  2023 modules.dep
-rw-r--r--.  1 root root   376223 Jun 12  2023 modules.dep.bin
-rw-r--r--.  1 root root      387 Jun 12  2023 modules.devname
-rw-r--r--.  1 root root      155 Jun  9  2023 modules.drm
-rw-r--r--.  1 root root       20 Jun  9  2023 modules.modesetting
-rw-r--r--.  1 root root     1579 Jun  9  2023 modules.networking
-rw-r--r--.  1 root root    88121 Jun  9  2023 modules.order
-rw-r--r--.  1 root root      822 Jun 12  2023 modules.softdep
-rw-r--r--.  1 root root   469102 Jun 12  2023 modules.symbols
-rw-r--r--.  1 root root   556890 Jun 12  2023 modules.symbols.bin
lrwxrwxrwx.  1 root root        5 Jun  9  2023 source -> build
-rw-r--r--.  1 root root   381249 Jun  9  2023 symvers.gz
-rw-------.  1 root root  6033045 Jun  9  2023 System.map
drwxr-xr-x.  2 root root        6 Jun  9  2023 systemtap
drwxr-xr-x.  2 root root        6 Jun  9  2023 updates
drwxr-xr-x.  2 root root       40 Jun 12  2023 vdso
-rwxr-xr-x.  1 root root 12513576 Jun  9  2023 vmlinuz
-rw-r--r--.  1 root root      160 Jun  9  2023 .vmlinuz.hmac
drwxr-xr-x.  2 root root        6 Jun  9  2023 weak-updates
```

```sh
$ find /lib/modules/5.14.0-325.el9.x86_64/kernel/ -type f | wc -l
3403
```

## Directory /usr/src 

```sh
$ tree -L 2 /usr/src/
/usr/src/
├── annobin
│   └── latest-annobin.tar.xz
├── debug
└── kernels
    └── 5.14.0-419.el9.x86_64
```

## Mainline

```sh
$ cd linux
```

```sh
$ ls
arch	 CREDITS	firmware  ipc	   lib		net	 security  virt
block	 crypto		fs	  Kbuild   MAINTAINERS	README	 sound
certs	 Documentation	include   Kconfig  Makefile	samples  tools
COPYING  drivers	init	  kernel   mm		scripts  usr
```

## Configuration Setup

```sh
$ cp /boot/config-$(uname -r) .config
$ make oldconfig
<You will be asked configuration questions not answered, for now hit Enter for all of them>
DesignWare Cores SATA support (SATA_DWC) [N/m/?] (NEW)
...
#
# configuration written to .config
#
```

## Compilation Kernel and Modules

```sh
$ make
```

```sh
$ ls
arch	 crypto		include  kernel       modules.builtin  scripts	 virt
block	 Documentation	init	 lib	      modules.order    security
certs	 drivers	ipc	 MAINTAINERS  net	       sound
COPYING  firmware	Kbuild	 Makefile     README	       tools
CREDITS  fs		Kconfig  mm	      samples	       usr
```

## Modules Installation

```sh
$ make modules_install
```

## Kernel Installation

```sh
$ make install
```

## Uname

Reboot your workstation and confirm the new version has been installed, print the Kernel Release

```
$ uname -a
Linux centos-c-48-sfo3-01 5.14.0-325.el9.x86_64 #1 SMP PREEMPT_DYNAMIC Fri Jun 9 19:47:16 UTC 2023 x86_64 x86_64 x86_64 GNU/Linux
```