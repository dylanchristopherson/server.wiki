# Firewalld

## General commands

    $ sudo systemctl enable/disable/start/stop/restart/status firewalld

    $ sudo firewall-cmd --list-all

    $ sudo firewall-cmd --help

    $ firewall-cmd --list-services

    $ firewall-cmd --list-ports

## Opening Ports


    $ sudo firewall-cmd --add-port=port-number/port-type

    $ sudo firewall-cmd --runtime-to-permanent      // Must run to make changes permanent (or use the --permanent flag and restart firewall)

## Closing Ports

    $ firewall-cmd --remove-port=port-number/port-type

### Example

    $ sudo firewall-cmd --add-port=80/tcp --permanent

## After changes

    $ sudo firewall-cmd --reload

## Other

Great general information

https://docs.fedoraproject.org/en-US/quick-docs/firewalld/

"
Any changes made while firewalld is running will be lost when firewalld is restarted. When firewalld is restarted, the settings revert to their permanent values.

These changes are said to be made in runtime mode.

To make the changes persistent across reboots, apply them again using the --permanent option. Alternatively, to make changes persistent while firewalld is running, use the --runtime-to-permanent firewall-cmd option.

If you make changes while firewalld is running using only the --permanent option, they do not become effective until firewalld is restarted. However, restarting firewalld briefly stops the networking traffic, causing disruption to your system.
"