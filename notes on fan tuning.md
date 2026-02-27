
# Goal
- Tune the fan speed from the command line.


# Devices


## `devinfo -v`
`
        intsmb0 pnpinfo vendor=0x1022 device=0x780b subvendor=0x103c subdevice=0x213d class=0x0c0500 at slot=20 function=0 dbsf=pci0:0:20:0
          smbus0
`

##  `pciconf -lBcv`: system management bus driver is `intsmb`

```
.
.
.

intsmb0@pci0:0:20:0:    class=0x0c0500 rev=0x3a hdr=0x00 vendor=0x1022 device=0x780b subvendor=0x103c subdevice=0x213d
    vendor     = 'Advanced Micro Devices, Inc. [AMD]'
    device     = 'FCH SMBus Controller'
    class      = serial bus
    subclass   = SMBus
.
.
.
```


## acpidump - ACPI device tree
```
    acpidump
    acpidump -dt
    acpidump -dt | more
```


# System Bios/DMI data
BIOS / SMBIOS / EFI / DMI System Information

## Smbios - info from log at boot
`grep smbios /var/log/dmesg.boot`
```
smbios0: <System Management BIOS> at iomem 0xf04c0-0xf04de
smbios0: Version: 2.8, BCD Revision: 2.7
```


## dmidecode
```
    dmidecode
    dmidecode | less
    dmidecode -t 27
    dmidecode -t 28
    dmidecode -t 34
    dmidecode -t 38
    dmidecode -t 41
    dmidecode -t 42
    dmidecode -t 40
    dmidecode -t 32
    dmidecode -t 30
```

```bash
dmidecode
# # dmidecode 3.5
# # SMBIOS entry point at 0x000f04c0
# Found SMBIOS entry point in EFI, reading table from /dev/mem.
# SMBIOS 2.8 present.
# 44 structures occupying 1884 bytes.
# Table at 0x000ECB50.

# Handle 0x0000, DMI type 0, 24 bytes
# BIOS Information
#         Vendor: AMI
#         Version: L40 v02.10
#         Release Date: 07/03/2015
#         Address: 0xF0000
#         Runtime Size: 64 kB
#         ROM Size: 1 MB
```


## biosdecode
`biosdecode`:
```
# biosdecode 3.5
ACPI 2.0 present.
        OEM Identifier: HPQOEM
        RSD Table 32-bit Address: 0x9C92B028
        XSD Table 64-bit Address: 0x000000009C92B088
SMBIOS 2.8 present.
        Structure Table Length: 1884 bytes
        Structure Table Address: 0x000ECB50
        Number Of Structures: 44
        Maximum Structure Size: 184 bytes
PNP BIOS 1.0 present.
        Event Notification: Not Supported
        Real Mode 16-bit Code Address: F000:C7E6
        Real Mode 16-bit Data Address: F000:0000
        16-bit Protected Mode Code Address: 0x000FC80E
        16-bit Protected Mode Data Address: 0x000F0000
PCI Interrupt Routing 1.0 present.
        Router Device: 00:14.3
        Exclusive IRQs: None
        Compatible Router: 1002:439d
        Device: 00:01, on-board
        Device: 00:02, on-board
        Device: 01:00, slot 17
        Device: 00:14, on-board
        Device: 00:16, on-board
        Device: 00:11, on-board
        Device: 09:00, on-board
        Device: 05:00, on-board
        Device: 00:12, on-board
        Device: 00:13, on-board
        Device: 00:10, on-board
Intel Multiprocessor present.
        Specification Revision: 1.4
        Configuration Table Address: 0x000FD480
        Mode: Virtual Wire
```





# sysctl - Device and Kernel Settings/Stats

## `sysctl dev.iicbus`
```
sysctl: unknown oid 'dev.iicbus'
```

## `sysctl -a | grep iic`
```
KLD iichid.ko: depends on hidbus - not available or version mismatch
linker_load_file: /boot/kernel/iichid.ko - unsupported file type
hw.i2c.iicbb_debug: 0
```


## `sysctl -a | grep smb | sort`
```
dev.intsmb.%parent:
dev.intsmb.0.%desc: AMD FCH SMBus Controller
dev.intsmb.0.%driver: intsmb
dev.intsmb.0.%location: slot=20 function=0 dbsf=pci0:0:20:0
dev.intsmb.0.%parent: pci0
dev.intsmb.0.%pnpinfo: vendor=0x1022 device=0x780b subvendor=0x103c subdevice=0x213d class=0x0c0500

dev.smbios.%parent:
dev.smbios.0.%desc: System Management BIOS
dev.smbios.0.%driver: smbios
dev.smbios.0.%location:
dev.smbios.0.%parent: nexus0
dev.smbios.0.%pnpinfo:

dev.smbus.%parent:
dev.smbus.0.%desc: System Management Bus
dev.smbus.0.%driver: smbus
dev.smbus.0.%location:
dev.smbus.0.%parent: intsmb0
dev.smbus.0.%pnpinfo:
device  smbios
```

## `sysctl -a | grep i2c`
```
hw.ixl.i2c_access_method: 0
hw.i2c.iicbb_debug: 0
```

## 
```
    sysctl -a | grep temperature
    sysctl -a | grep fan
    sysctl -a | grep speed
    sysctl -a | grep dev\.cpu
    sysctl -a | less
    sysctl -a | grep amdtemp
    sysctl -a | grep dev\.cpu
    sysctl -a | grep temp
    sysctl -a | grep intsmb
    sysctl -a | grep ipmi
    sysctl -a | grep smbus
    sysctl -a | grep intsmb0

```



# Device Drivers - Static and Dynamic

### load drivers
https://unix.stackexchange.com/questions/611710/freebsd-i2c-devices-dev-iicn-ido-not-exist




```bash
kldload iicbus
# kldload: can't load iicbus: module already loaded or in kernel

kldload iic
kldload iicbb
# kldload: can't load iicbb: module already loaded or in kernel

kldload iicsmb
kldstat
# Id Refs Address                Size Name
#  1   46 0xffffffff80200000  339ce08 kernel
#  2    1 0xffffffff8359d000   37cc98 vmm.ko
#  3    1 0xffffffff8391b000    1e2b0 opensolaris.ko
#  4    1 0xffffffff8393a000   5d7790 zfs.ko
#  5    1 0xffffffff849f8000     2220 cpuctl.ko
#  6    1 0xffffffff849fb000     3210 intpm.ko - intel/amd power management driver
#  7    2 0xffffffff849ff000     2178 smbus.ko - Unified system to access SMB (system Management bus) controllers, over i2c 2-wire
#  8    1 0xffffffff84a02000     9288 aesni.ko
#  9    1 0xffffffff84a0c000     4408 cryptodev.ko
# 10    1 0xffffffff84a11000     3158 amdtemp.ko
# 11    1 0xffffffff84a15000     2130 amdsmn.ko - AMD system management network
# 12    1 0xffffffff84a18000     21cc nmdm.ko
# 14    1 0xffffffff84a1b000     22a8 iic.ko
# 15    1 0xffffffff84a1e000     2220 iicsmb.ko - support SMB commands over iicbus over smbus system

kldload iichid
    -> hidbus

kldload amdsmb # amd SMBus controller

```

## load drivers 2
https://man.freebsd.org/cgi/man.cgi?query=iicbus&sektion=4&apropos=0&manpath=FreeBSD+14.0-RELEASE

```bash
kldload iic
kldload ic
kldload iicsmb

kldstat
# Id Refs Address                Size Name
#  1   53 0xffffffff80200000  339ce08 kernel
#  2    1 0xffffffff8359d000   37cc98 vmm.ko
#  3    1 0xffffffff8391b000    1e2b0 opensolaris.ko
#  4    1 0xffffffff8393a000   5d7790 zfs.ko
#  5    1 0xffffffff849f8000     2220 cpuctl.ko
#  6    1 0xffffffff849fb000     3210 intpm.ko
#  7    3 0xffffffff849ff000     2178 smbus.ko
#  8    1 0xffffffff84a02000     9288 aesni.ko
#  9    1 0xffffffff84a0c000     4408 cryptodev.ko
# 10    1 0xffffffff84a11000     3158 amdtemp.ko
# 11    1 0xffffffff84a15000     2130 amdsmn.ko
# 12    1 0xffffffff84a18000     21cc nmdm.ko
# 16    1 0xffffffff84a1b000     2248 amdsmb.ko
# 17    1 0xffffffff84a1e000     22a8 iic.ko
# 18    1 0xffffffff84a21000     2138 if_ic.ko
# 19    1 0xffffffff84a24000     2220 iicsmb.ko
```





# Probe SMB system management bus
## command interface

PROBE Send/Receive messages over an SMBus `smbmsg -p`
```
smbmsg: Cannot open /dev/smb0: No such file or directory
```

## Probe i2c bus

`i2c -r -v`
```
dev: /dev/iic0, addr: 0x49306994, r/w: r, offset: 0x00, width: 8, count: 1
Error opening I2C controller (/dev/iic0): No such file or directory
```





# Unsupported

## IPMI Intelligent Platform Management Interface (remote management)

### drivers
``` bash
kldstat ipmi
kldstat -m ipmi
kldstat -m /boot/kernel/ipmi.ko
ls /boot/kernel/ipmi.ko
kldload ipmi
```

### ipmitool interface
```bash
ipmitool sensor #sensor data
ipmitool sdr # sensor data
# Could not open device at /dev/ipmi0 or /dev/ipmi/0 or /dev/ipmidev/0: No such file or directory    

    ipmitool   
    ipmitool --help

ls /dev/i*   
ls /dev/ip*
ls /dev/smb*

kldunload ipmi      
```
