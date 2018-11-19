## Kernel Arguments Passing

### Register convention

Register 4 up to 7 are used by gcc for arguments passing between functions. On the Linux kernel we are going to use them for arguments passing from the bootloader to the kernel.

* $4 will contain a pointer to the kernel command line
* $5 will contain a pointer to the device tree
* $6 will contain the start of the initrd
* $7 will contain the end of the initrd

If not otherwise configured the kernel will assume that these arguments are passed to it unless the content of these registers is zero.

### Force builtin <xyz>

There will be a Kconfig option to force the use of builtin arguments. This will make the kernel ignore the ones passed to it by the bootloader even if they are specified.