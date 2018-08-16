# oopt

`oopt` is a CLI to configure OOPTOS system.
This document explains how to use `oopt`.

## system related commands

`init`, `reboot`, `stop`, `status` are system related commands.

### oopt init

`init` command initialize the system. All configuration will be reverted to the factory default.
This command fails if the system is already initialized. To force the initialization, add `-f`.

### oopt reboot

`reboot` command reboots the OOPTOS system (not OS). Internally it reboots OOPTOS containers with
existing configurations. This command doesn't touch to the configuration. To clear all the changes you made,
use `oopt init -f`.

### oopt stop

`stop` command stops the OOPTOS system. Internally it stops OOPTOS containers.
To restart the containers, use `oopt reboot`.

### oopt status

`status` command shows OOPTOS container status. Internally it just executing `kubectl get pods` for now.
To get more detailed information, use `kubectl` instead.

## configuration system commands

`commit`, `diff`, `dump`, `rollback` are configuration system commands.

## configuration commands

`optical-module`, `port`, `interface` are configuration commands.
Reading [system configuration](https://github.com/osrg/oopt/wiki/OOPTOS-user-manual#system-configuration) in OOPTOS user manual is recommended to understand how these commands work.