This guide explains how you get a vanilla LEDE device up and running. The steps also apply to OpenWRT.

Firstly, make sure you've installed LEDE! This guide does not cover this.

### Connect to the device

By default, the device has no Internet connection. You're going to have to configure a few things.

Firstly, plug an ethernet cable into the device you're setting up - connect the other end to your computer.

Set your network settings so you can access the device. 

```
IP Address: 192.168.1.100
Subnet: 255.255.255.0
Router: 192.168.1.1
```

Make sure you can ping the device:

```
% ping 192.168.1.1
PING 192.168.1.1 (192.168.1.1): 56 data bytes
64 bytes from 192.168.1.1: icmp_seq=0 ttl=64 time=0.344 ms
64 bytes from 192.168.1.1: icmp_seq=1 ttl=64 time=0.318 ms
64 bytes from 192.168.1.1: icmp_seq=2 ttl=64 time=0.268 ms
64 bytes from 192.168.1.1: icmp_seq=3 ttl=64 time=0.284 ms
```

SSH to the device:

```
ssh root@192.168.1.1
```

The default password is 'root'

### Change default SSH password

Once in, change the password to something else, otherwise you'll get locked out.

```
root@LEDE:~# passwd root
```

### Update firewall and network

Allow ssh via the wan port:

```
vi /etc/config/firewall
```

Add the following to the bottom of the file:

```
config rule
        option src              wan
        option dest_port        22
        option target           ACCEPT
        option proto            tcp
```

Then update the network so the device can access the Internet:

```
vi /etc/config/network
```

Change the file as so:

```
config interface 'loopback'
        option ifname 'lo'
        option proto 'static'
        option ipaddr '127.0.0.1'
        option netmask '255.0.0.0'

config interface 'wan'
        option ifname 'eth0'
        option proto 'dhcp'
        option type 'bridge'
```

You can leave the lan if you so require. You might need to change 'eth0' to something else, depending on your device type.

Reboot the box, unplug your ethernet cable and make sure it's connected to the Internet.

### Check it's online

Once you've rebooted it, figure out what IP the WAN port has, then ping it:

```
ping 10.0.1.123
1 packets transmitted, 1 packets received, 0% packet loss
```

You should be able to ssh via the new IP:

```
ssh root@10.0.1.123
root@10.0.1.123's password:

BusyBox v1.25.1 () built-in shell (ash)

     _________
    /        /\      _    ___ ___  ___
   /  LE    /  \    | |  | __|   \| __|
  /    DE  /    \   | |__| _|| |) | _|
 /________/  LE  \  |____|___|___/|___|                      lede-project.org
 \        \   DE /
  \    LE  \    /  -----------------------------------------------------------
   \  DE    \  /    Reboot (17.01.1, r3316-7eb58cf109)
    \________\/    -----------------------------------------------------------
```