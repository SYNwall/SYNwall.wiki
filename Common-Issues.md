
## "SYNwall: Looks like some modules needed for UDP tracking are missing" debug message in /var/log/messages

_As a side effect of this, you can notice delays in establishing connections_

**Solution**: This error occurs when you have UDP protocol enabled, but you miss the "CONNTRACK" module
in the Kernel. If it is not automatically loaded, you can force it by issuing:

```iptables -A OUTPUT -m conntrack -p udp --ctstate NEW,RELATED,ESTABLISHED -j ACCEPT```

     
## "error: ‘KBUILD_MODNAME’ undeclared (first use in this function)" at compile time

**Solution**: on some older kernels, the Makefile is not fully compatible. This error usually appears when compiling both SYNwall and SYNgate modules.
As a workaround you can run:

```make SYNWALL=1```

or

```make SYNGATE=1```

## "SYNauth: OUTGOING not enough space on skb" debug message in /var/log/messages

**Solution**: This is not an error, it's just an informative message saying that SYNwall had to enlarge the Socket Buffer. Until you don't see something like _"OUTGOING skb expand failed"_ you are safe

## "WARNING: CPU: 0 PID: 463 at net/core/dev.c:2461 skb_warn_bad_offload+0xac/0xfc" at boot time in Raspberry Pi

**Solution**: Issue saw on Raspberry Pi 3. Looks like this happens if the module is loaded too early and may be conflicting with some other drivers. To solve it, just load it at the end of the boot process, for example by adding in ```/etc/crontab``` something like:

```
# Starts SYNwall
@reboot root /bin/sleep 30 && /sbin/modprobe SYNwall
```

## modprobe fails with "Operation not permitted" and "Lockdown: modprobe: Loading of unsigned module is restricted; see man kernel_lockdown.7" appears in logs

**Solution**: This may be due to the "Kernel Lockdown" [feature](https://git.kernel.org/pub/scm/linux/kernel/git/dhowells/linux-fs.git/commit/?h=lockdown-20180330&id=d78bf678059f83e22bec8ada1a448e22b9b90203). 

You may have to disable the feature to load the module:

```
# echo 1 > /proc/sys/kernel/sysrq
# echo x > /proc/sysrq-trigger
```

Check [here](https://unix.stackexchange.com/questions/543576/modprobe-fails-with-operation-not-permitted/543580) for more information

## avahi-daemon crashes on startup or shutdown

With some very specific ARM configuration a crash of the `avahi-daemon` has been observed, when the daemon is stopped (so it is visible at shutdown time usually). At this time it is not clear if the problem is in SYNwall or somewhere else. If you see it, please open an issue so we'll try to investigate.

**Solution**: the quick solution is to disable the `avahi-daemon` if not needed.

## "cc1: error: code model kernel does not support PIC mode" error at compile time

Kernel does not support Position Independent Code, so if your compiler is defaulting to this, you may want to disable the PIE for the SYNwall compilation.

**Solution**: add the flag `-fno-pie` in the Makefile, modifying the `ccflags-y` as follow:

```
ccflags-y += -O2 -Wall $(DEBUG) $(DBGLVL) -fno-pie
```
