If you can't find your device on the board list, you can add it on your own.

The profiles files can be found [Here](https://github.com/mylittletony/SocketMan/blob/master/boards.yml)

```
belkin_ac1750db:
  lan_wan:  ["eth1", "eth0"]
  radios:   ["radio1", "radio0"]
  switch:   ["2 3 4 5 6", "0 1"]
  require_mode: "ac"
```
## Index:

```
belkin_ac1750db:
```

This is the name of your device as found in ```/tmp/sysinfo/model```

*This needs to be all lowercase and use underscore where there's a space or hyphen (or other special character).*

```
lan_wan:  ["eth0.1", "eth0.2"]
```
Specify the LAN and WAN interface.

```
radios:   ["radio1", "radio0"]
```
```"radio1"``` is the 2.4GHz, while the second element ```"radio0"``` is the 5GHz

If the device is a single radio, don't add the second element

```
  switch:   ["0t 2 3 4 5", "0t 1"]
```
Define the switch config. This will create the switch block and add the switch_vlans.

The first element ```"0t 2 3 4 5"``` is vlan1 and ```"0t 1"``` vlan2 - which are linked to eth0.1 (lan) and eth0.2 (wan)

You can look at ```/etc/config/network``` to see if your device has a switch.

If your device does not have a switch, you don't need to add this.

```
  require_mode: "ac"
```
If the device is 11ac, you need to specify this in the config.

