# Getting Started

> _So, you want to learn how to become a Linux kernel developer?_ [HOWTO do Linux kernel development](https://www.kernel.org/doc/html/latest/process/howto.html)

## System Under Test

```sh
$ ssh 
$ cd /mnt/volume_sfo3_01
```

## Prerequisites

### Ubuntu

```sh
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install git build-essential linux-headers-$(uname -r) fakeroot libncurses5-dev libssl-dev ccache
$ sudo apt-get install linux-tools-common linux-cloud-tools-generic linux-tools-generic
$ sudo apt-get install build-essential flex bison
$ sudo apt-get install libelf-dev libnewt-dev libdw-dev libaudit-dev libiberty-dev libunwind-dev libcap-dev libzstd-dev libnuma-dev libssl-dev python3-dev python3-setuptools binutils-dev gcc-multilib liblzma-dev
$ sudo apt-get install perl
```

### CentOS

```sh
$ yum install perf git bc
$ yum group install "Development Tools"
$ yum install bc

```

## The Linux Kernel Source

```sh
$ git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

```
$ cd linux
$ ls
arch     crypto         fs       Kconfig      Makefile  scripts   virt
block    debian         include  kernel       mm        security
certs    Documentation  init     lib          net       sound
COPYING  drivers        ipc      LICENSES     README    tools
CREDITS  firmware       Kbuild   MAINTAINERS  samples   usr
```

```sh
$ cp /boot/config-$(uname -r) .config
$ yes '' | make oldconfig
$ make -j `getconf _NPROCESSORS_ONLN`
$ sudo make modules_install install
```

```sh
$ make binrpm-pkg -j40
$ make rpm-pkg -j40
```