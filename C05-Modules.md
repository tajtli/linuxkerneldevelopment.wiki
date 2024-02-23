# Linux Kernel Modules

> In computing, a loadable kernel module (LKM) is an object file that contains code to extend the running kernel, or so-called base kernel, of an operating system. LKMs are typically used to add support for new hardware (as device drivers) and/or filesystems, or for adding system calls. When the functionality provided by a LKM is no longer required, it can be unloaded in order to free memory and other resources.  [Wikipedia](https://en.wikipedia.org/wiki/Loadable_kernel_module)

## Lsmod

> Show the status of modules in the Linux Kernel

Let's look at two modules

```sh
$ lsmod | grep pcspkr
pcspkr                 16384  0
```

__Challenge__

Find out where button and pcspkr are under:
- /lib/modules/
- Kernel Configuration
- Mainline

## Hello World Module Source Code

Make a "helloworld" directory

```sh
$ mkdir helloworld
```

Create helloworld.c file under our helloworld directory and add the C code below, this is a simple Hello World Kernel Module

```sh
$ helloworld.c
```

```sh
#include <linux/init.h>
#include <linux/kernel.h>
#include <linux/module.h>

static int module_init_function(void)

{
    printk(KERN_INFO "Module? Hello!\n");
    return 0;
}

static void module_exit_function(void)
{
    printk(KERN_INFO "Module? Bye!\n");
}

MODULE_LICENSE("GPL");
MODULE_AUTHOR("xe1gyq");
MODULE_DESCRIPTION("My First Linux Kernel Module");

module_init(module_init_function);
module_exit(module_exit_function);
```

## Hello World Module Makefile

Create the Makefile under helloworld directory and add the code below

```sh
$ nano Makefile
obj-m += helloworld.o

all:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules
clean:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```

## Hello World Module Compilation

```
$ ls
helloworld.c  Makefile
```

Now compile your Hello World Module

```sh
$ make
make -C /lib/modules/4.12.0-kali2-amd64/build M=/home/user/helloworld modules
make[1]: Entering directory '/usr/src/linux-headers-4.12.0-kali2-amd64'
  CC [M]  /home/user/helloworld/helloworld.o
  Building modules, stage 2.
  MODPOST 1 modules
  CC      /home/user/helloworld/helloworld.mod.o
  LD [M]  /home/user/helloworld/helloworld.ko
make[1]: Leaving directory '/usr/src/linux-headers-4.12.0-kali2-amd64'
```

## Hello World Module Files

```sh
$ ls
helloworld.c  helloworld.ko  helloworld.mod.c  helloworld.mod.o  helloworld.o  Makefile  modules.order	Module.symvers
```

```sh
$ modinfo helloworld.ko
```

```sh
$ insmod helloworld.ko
```

```sh
$ dmesg
```

```sh
$ lsmod
```

```sh
$ cat /proc/modules
```

```sh
$ rmmod helloworld
```

```sh
$ dmesg
```