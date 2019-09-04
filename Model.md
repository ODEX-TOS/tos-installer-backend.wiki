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

## models

* [Disk](https://github.com/ODEX-TOS/tos-installer-backend/wiki/diskModel)
* [Partition](https://github.com/ODEX-TOS/tos-installer-backend/wiki/PartitionModel)
* [LogicVolume](https://github.com/ODEX-TOS/tos-installer-backend/wiki/logicVolumeModel)
* [Script](https://github.com/ODEX-TOS/tos-installer-backend/wiki/ScriptModel)
* [Package](https://github.com/ODEX-TOS/tos-installer-backend/wiki/packageModel)
* [System](https://github.com/ODEX-TOS/tos-installer-backend/wiki/system)
* [Network](https://github.com/ODEX-TOS/tos-installer-backend/wiki/Network)
* [Chroot](https://github.com/ODEX-TOS/tos-installer-backend/wiki/chrootModel)
* [User](https://github.com/ODEX-TOS/tos-installer-backend/wiki/userModel)

## Extra must know info

A model on its own doesn't do anything. It is only used to perform actions specified in the `execution` array. If you want to know more about that array look up execution in the wiki.
A full example of how everything interacts with each other can be found in the readme