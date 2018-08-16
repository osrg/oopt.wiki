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

`commit`, `diff`, `dump` are configuration system commands. `oopt` is using [git](https://git-scm.com/) internally to manage the configuration history. Every configuration changes which are done by [configuration commands]() are staged and not reflected into the hardware until `commit` command is executed.

### oopt commit

`commit` command commits the accumulated configuration changes to the hardware. It also creates internal git commit.

### oopt diff

`diff` command shows the current accumulated configuration changes. It is a good practice to use this command before executing `commit` to confirm the changes are what you are expecting.

### oopt dump

`dump` command shows the whole current running configuration combined with accumulated configuration changes. 

## configuration commands

`optical-module`, `port`, `interface` are configuration commands.

Reading [system configuration](https://github.com/osrg/oopt/wiki/OOPTOS-user-manual#system-configuration) in OOPTOS user manual is recommended to understand how these commands work together.

Executing a configuration command without any argument dumps the list of the current running configuration.
Passing a name as the 1st argument dumps the current running configuration for it.
Adding configuration arguments after the name configures the specific component.

For example,

running `optical-module` command without any argument.

```
$ oopt optical-module
{
   "config": {
      "name": "Opt8"
   },
   "name": "Opt8"
}
{
   "config": {
      "name": "Opt1"
   },
   "name": "Opt1"
}
{
   "config": {
      "name": "Opt2"
   },
   "name": "Opt2"
}
{
   "config": {
      "name": "Opt3"
   },
   "name": "Opt3"
}
{
   "config": {
      "name": "Opt4"
   },
   "name": "Opt4"
}
{
   "config": {
      "name": "Opt5"
   },
   "name": "Opt5"
}
{
   "config": {
      "name": "Opt6"
   },
   "name": "Opt6"
}
{
   "config": {
      "name": "Opt7"
   },
   "name": "Opt7"
}
```

passing a name as 1st argument.

```
$ oopt optical-module Opt1
{
   "config": {
      "name": "Opt1"
   },
   "name": "Opt1"
}
```

adding configuration arguments.

```
$ oopt optical-module Opt1 modulation-type DP_16QAM
```

### oopt optical-module

- `oopt optical-module <name> state`
- `oopt optical-module <name> frequency`
  - `oopt optical-module <name> frequency channel <channel number>`
  - `oopt optical-module <name> frequency grid [GRID_50GHZ|GRID_33GHZ|GRID_25GHZ|GRID_100GHZ]`
- `oopt optical-module <name> modulation-type [DP_QPSK|DP_16QAM]`
- `oopt optical-module <name> prbs [on|off]`
- `oopt optical-module <name> losi [on|off]`
- `oopt optical-module <name> enable`
- `oopt optical-module <name> disable`

### oopt port

- `oopt port <name> breakout-mode`
  - `oopt port <name> breakout-mode channel-speed [SPEED_100GB|SPEED_10GB|SPEED_40GB|SPEED_50GB|SPEED_25GB]`
  - `oopt port <name> breakout-mode num-channels <number of channels>`