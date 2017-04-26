The package repository cand be found here - https://packages.ctapp.io/

You can either download the package directly for your arch or add the feed.

### Adding the feed

Have a look at your `/etc/openwrt_release` file to identify what branch you are using ( snapshot or 17.01 ) and 
the arch.

After you have those details, head over to the package repository and select the appropriate directory.
Download the key-build.pub to your device and install it 

`opkg-key add /DOWNLOAD_LOCATION/key-build.pub`

You can now move add the feed's link to your local customfeeds.
Get the directory URL and add it to `/etc/opkg/customfeeds.conf`

`echo src/gz ct-feed https://packages.ctapp.io/beta/lede/lede-17.01/mips_24kc/ct >> /etc/opkg/customfeeds.conf`

Run an update and install SocketMan

```
opkg update
opkg install socketman
```


All set, ready to go!

Alternatively, you can use the [installer](https://github.com/cucumber-tony/SocketMan/wiki/Auto-Installer) script which will do this for you automatically.