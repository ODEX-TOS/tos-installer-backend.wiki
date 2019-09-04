In the data.yml file you have execution steps. steps describe the action that happens on your installation environment. For example building a partition table from a disk, or mounting all partition on a disk, checking for network connection etc.

Everything that should be defined as an execution step should be inside this block
```yaml
execution:
   # your steps should be defined here as a yaml array
   # eg
   - step1:
   - step2:
      option: "foo"
      option:
        - bar
```

## Execution steps
* [Partition table](https://github.com/ODEX-TOS/tos-installer-backend/wiki/partitiontable)
* [Formatting](https://github.com/ODEX-TOS/tos-installer-backend/wiki/Formatstep)
* [Mounting](https://github.com/ODEX-TOS/tos-installer-backend/wiki/Mountstep)
* [Bootstrap](https://github.com/ODEX-TOS/tos-installer-backend/wiki/Bootstrapstep)
* [Fstab](https://github.com/ODEX-TOS/tos-installer-backend/wiki/fstabStep)
* [Script](https://github.com/ODEX-TOS/tos-installer-backend/wiki/scriptStep)
* [Network](https://github.com/ODEX-TOS/tos-installer-backend/wiki/networkStep)
* [System](https://github.com/ODEX-TOS/tos-installer-backend/wiki/systemsetupStep)
* [User](https://github.com/ODEX-TOS/tos-installer-backend/wiki/createUserStep)
* [Bootloader](https://github.com/ODEX-TOS/tos-installer-backend/wiki/bootloaderStep)
* [Packages](https://github.com/ODEX-TOS/tos-installer-backend/wiki/packageStep)
* [Chroot](https://github.com/ODEX-TOS/tos-installer-backend/wiki/chrootStep)