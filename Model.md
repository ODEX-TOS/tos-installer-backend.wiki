## Model

In the `data.yml` file you have models. Models describe the state of your installation environment. For example how a disk should look like, or what the system specs are.

Everything that should be defined in a model should look be inside this block
```yaml
models:
   # your models should be defined here as a yaml array
   # eg
   - model1:
   - model2:
      option: "foo"
      option:
        - bar
```

Lets look at all options in detail

### Network
The network model defines the options needed to connect to a network

It looks like this
```yaml
models:
 - network:
    ssid: "your_ssid"
    password: "your_password"
```
You can only list one single network to connect to.
Both `ssid` and  `password` are required options.
If you wish to use this model add `network` as a build step in the execution array

### system
The system model defines basic properties needed on a new system.

It looks like the following
```yaml
models:
  - system:
      local: "en_US.UTF-8"
      keymap: "be-latin1"
      hostname: "tos"
      password: "123"
```

All options of `system` are optional. Default values are located in the `config.yaml` file. If no such file exists then the above are the default
* `local` specifies the language your system will use. The format is as defined in `/etc/locale.gen`
* `keymap` : the keymap to use. The format is defined as per `/usr/share/kbd/keymaps/**/*.map.gz`. Ommit the .map.gz from this name
* `hostname`: the hostname of your system. This can be any string
* `password`: the password assigned to root

If you wish to use this model add `systemsetup` as a build step in the execution array

### script

A script is a custom shell script that can be executed during the installation.

A script model looks like the following
```yaml
models:
 - scripts:
      - script:
          name: "script1"
          file: "test.sh"
          command: "echo hello world"
```

You define your script in a `scripts` array. Each script must have a `name` parameter. If none is supplied you can't call that script.
A script can either have a `file` or `command` attribute.
The `file` attribute will execute a shell script located in a file in the above case `test.sh`. This can be any path or file

If no file is provided than you need to specify the `command` property. This is a simple command or series of commands to execute.
> You can also have a multiline command as such

```yaml
- scripts:
      - script:
          name: "script1"
          command: |
            echo "this is"
            echo "a multiline command"
```

If you want multiple script do the following

```yaml
  - scripts:
      - script:
          name: "script1"
          command: "echo first script"
      - script:
          name: "script2"
          file: "script2.sh"
```

If you wish to use this model add `script: name` as a build step in the execution array. Where name is the name of your script

### package
A package is a command listing all packages that you can install

Lets look at a quick example

```yaml
models:
  - packages:
      - package:
          name: "package1"
          install: "pacman -Syu --noconfirm"
          packagefile: "packages.txt" # either from a file
      - package:
          name: "package2"
          package: # or a list in this format
            - vim
            - nano
```

packages are defined in the `packages` array as `package` objects. Each object must have a `name` option as this is used to identify which packages to install in the execution step
Here are the optional package steps
* `install` the command used to install the software
* `package` an array of packages to install
* `packagefile` a file containing packages (each package needs to be on a separate line

If both package and packagefile are provided the packagefile will be read

If you wish to use this model add `packages: name` as a build step in the execution array. Where name is the name of your package

### user
A user model holds all information to make a new user.
You can make multiple users thus each user should be in the `users` array
Here is an example
```yaml
models:
  - users:
      - user:
          name: "alpha" # user by the name alpha
          password: "123" # the password of said user
      - user:
          name: "zetta"
          password: "456"
          shell: "/bin/zsh" # default shell for the user
          groups: # the groups the user is in
            - wheel
            - power
```
At least the `name` and `password` must be specified
Optionally you can specify either a `shell` or `groups` or both
You can change all default of the user in the `config.yaml` file
If no option is provided and no config.yaml file is present
then these are the defaults
```yaml
 shell: "/bin/bash" # default shell for the user
 groups: # the groups the user is in
  - audio
  - lp
  - optical
  - storage
  - video
  - wheel
  - games
  - power
```

If you wish to use this model add `createuser: name` as a build step in the execution array. Where name is the name of your user

### chroot
A chroot model is a model that changes root to a different filesystem. It is used to "change" the default system location. This model will "chroot" into your freshly installed system.
This is an example

```yaml
models:
  - chroots:
      - chroot:
          name: "alpha" # name of the user to chroot
          mount: "/media" # alternative mountpoint to chroot to
      - chroot:
          name: "root"
```

The `name` is needed to identify in the execution step which chroot should be user

`mount` is an optional argument with its default located in `config.yaml` if it doesn't exist the default is `/mnt`

If you wish to use this model add `chroot` as a build step in the execution array.

### Disk
A disk represents a storage medium. It is used to partition/format/mount filesystems
It is the most complex and big model of all thus we split this model into multiple categories

Lets get started
It looks like this
```yaml
models:
  - disks:
      - disk:
          device: "/dev/sda" # can also be /dev/disk/by-uuid or a command in the form $(command here)
          size: "499G"
          gpt: true # is the partitiontable gpt or msdos (by default gpt if not set)
          table: true # by default a new partitiontable is generated. If set to false an exisiting partitiontable will be altered
          partitions:
            - partition:
               # partition model here
            - partition:
               # partition model here
```

You can have multiple disk that is why it is an array of disks
A disk must have a `device` option. This options defines which disk to use
The `device` option should be a file-path pointing to the disk object. It can be a canonical name, uuid or something else. You can also use command substitution to "search" for the disk eg something like this `$(find /dev -type b | tail -n1)`
optional parameter `gpt` is a boolean that defines if your disk's partitiontable is `EFI` or `MBR` if gpt is `True` it is a EFI partitiontable otherwise it is `MBR`
If this option is not provided it defaults to `EFI`
`size` is an optional parameter that tells us the size of a disk. It can be in bytes or in human readable format eg `K,M,G,T,P`
`table` is a Boolean telling us if we need to generate a new partitiontable or alter an exisiting one. By default we generate a brand new table 
The last parameter is an array of `partitions` it should at least contain 2 partitions one for `boot` and on for the `root` filesystem.

### partition
A partition model is a model that defines a single partition inside a disk. Partitions are a submodel of a disk and can only be specified under the disk model.

It look like the following
```yaml
models:
 - disks:
   - disk:
      - partition:
                name: "efi" 
                mount: "/boot/efi" 
                filesystem: "fat32" 
                start: "1MiB" 
                end: "200MiB"
```
A partition must have at least all these options provided
* The `name` is the canonical name of the partition
* The `mount` is the location in the new system where to mount the partition
* The `filesystem` is the new filesystem that is on the partition
* The `start` is the start location of the partition on the disk
* The `end` is the end location of the partition on the disk

filesystem can be one of the following:
* fat32 (efi partitions should be fat32)
* swap (for swap partitions)
* luks (for luks encrypted partitions)
* ext4
* btrfs

The start and end section of the partition are as parted describes the start/end of a partition. It can be in human readable format or in percentage

You can also resize a partition (only use this is your are altering an existing partitiontable) If you generate a new table you can't "resize" something

```yaml
models:
 - disks:
   - disk:
      - partition:
                name: "efi" 
                mount: "/boot/efi" 
                filesystem: "fat32" 
                resize: true
                size: "100GB"
```

In the yaml above you can see that we don't need the `start` and the `stop` location. That is because we are altering an existing partition (because resize is true) and we can get the information from there.
When resizing an existing partition you need to specify the new size. This accepts the same syntax as a `start or end` block

The following is an example of optional options
```yaml
models:
   - disks:
       -disk:
           # disk information
           - partitions:
             partition:
                name: "root"
                mount: "/"
                filesystem: "luks"
                start: "8GiB"
                end: "100%"
                resize: true # only use this if altering an exisiting partition
                size: "100GB" # size must be specified if resizing and start,end are ignored
                offset: 8
                encrypted: True
                password: "your_password"
                logicvolumes:
                   # your logic volume
                 
```
If you use encryption these are the things you must do
* encrypted must be set to True
* a encryption password must be provided
* filesystem must be luks
* you must have logicvolumes setup

`offset` is a special parameter of a partition. This is the offset in a partitiontable. by default we calculate the value as the index of the array of partitions you have provided in the model. However when altering a partitiontable the generated value can be wrong. Thus you can specify your own offset this way we don't override existing partitions on a partitiontable

### logic volumes
A logic volume is a "subpartition" so to speak.
A logic volume is rather simple
Logic volumes can only exists as a subtype of a partition
It looks like the following

```yaml
- volume:
  name: "root"
  size: "200G"
  mountpoint: "/"
```

All options are needed
They do the following
* `name` the name to assign the logic volume
* `size` The size of the logic volume in bytes or human readable form
* `mountpoint`: The same as a partition. The mountpoint to mount this logic volume to

## Extra must know info

A model on its own doesn't do anything. It is only used to perform actions specified in the `execution` array. If you want to know more about that array look up execution in the wiki.
A full example of how everything interacts with each other can be found in the readme