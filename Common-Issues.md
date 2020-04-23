
## "SYNwall: INCOMING UDP conntrack info invalid. May be we are missing a module" debug message in /var/log/messages

_As a side effect of this, you can notice delays in establishing connections_

**Solution**: This error occurs when you have UDP protocol enabled, but you miss the "CONNTRACK" module
in the Kernel. If it is not automatically loaded, you can force it in different ways:

```modprobe nf_conntrack_ipv4```

or 

```iptables -A OUTPUT -m conntrack --ctstate NEW,RELATED,ESTABLISHED -j ACCEPT```

     
## "error: ‘KBUILD_MODNAME’ undeclared (first use in this function)" at compile time

**Solution**: on some older kernels, the Makefile is not fully compatible. Try the following

```obj-m := SYNwall.o

PWD := $(shell pwd)
KERNEL := /lib/modules/$(shell uname -r)/build
DEBUG := 0
DBGVLV := 0
SYNwall-objs += SYNwall_netfilter.o SYNquark.o SYNauth.o
ccflags-y += -O2 -Wall -DDEBUG -DDBGLVL

all:
        make -C $(KERNEL) M=$(PWD) modules
        strip --strip-debug *.ko
        rm -r -f *.mod.c .*.cmd *.symvers *.o

clean:
        make -C $(KERNEL) M=$(PWD)
```

## "SYNauth: OUTGOING not enough space on skb" debug message in /var/log/messages

**Solution**: This is not an error, it's just an informative message saying that SYNwall had to enlarge the Socket Buffer. Until you don't see something like _"OUTGOING skb expand failed"_ you are safe