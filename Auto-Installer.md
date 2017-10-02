You can use this script to quickly install a precompile SocketMan package.
What the script will do:
- Detect the OpenWRT/LEDE version
- Detect the architecture
- Adds the right Cucumber feed
- Install SocketMan and dependencies

## Prerequirements : 

a) An OpenWRT/LEDE device.

b) A WAN interface.

c) The device needs to have a working internet connection.

d) Enough space on the device to install the packages and dependencies - 8 MB will do.

e) You need to make sure the device can communicate with the OpenWRT/LEDE package repository

## Installation:

1) Connect to your device via SSH.

In case you haven't changed any networks settings, the IP should be 192.168.1.1 and it can only be accessible while connected to one of the LAN ports or the SSID.



2) Update your package list.

`opkg update`


3) Install curl

`opkg install curl`


4) Install SocketMan

`curl -k https://raw.githubusercontent.com/AndrewMargarit/socketman-installer/master/install | ash`


5) Make sure Socketman is running.

`ps | grep socketman`


6) Add the device to your Cucumber Location

The WAN mac found is located in `/etc/mac` , which you can use when adding your device to CT.
If you are not familiar with the process, you can find more details [Here](http://docs.cucumberwifi.io/article/85-adding-a-box-to-cucumber-tony) 

You are all set!



## Troubleshooting:

If you find that your device is not initialising, it might be because the board profile is not added to our database.

In this case, contact support via the dashboard or you can add your board yourself [here](https://github.com/mylittletony/SocketMan/blob/master/boards.yml)