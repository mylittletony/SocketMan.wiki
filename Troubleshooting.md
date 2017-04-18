You can run SocketMan in the foreground in order to troubleshoot different issues.
Before you run it in the foreground, make sure has been stopped.

``` /etc/init.d/socketman stop```

After this, you can start it in the foreground

`/usr/bin/socketman --config=/etc/socketman`

## 

> **404 Message**

`DEBUG http.c:277: Initializing against https://api.ctapp.io/api/v2/init`
`DEBUG http.c:315: Could not initialize, device not found (404).`
`DEBUG http.c:277: Initializing against https://api.ctapp.io/api/v2/init`
`DEBUG http.c:315: Could not initialize, device not found (404).`

1) If this device was previously initialised, you will need to reset it from CT.
2) Check that the right MAC address is added to your location.
3) Check your Location Security Settings - <http://docs.cucumberwifi.io/article/454-device-security-levels/>




> **Error opening file!**

1) Make sure you have selected the correct config location ```/etc/socketman``` and not a directory

> **Data could not be sent (0)**

1) Check your internet connection.
2) Make sure you have libcurl 7.53.1 installed. 7.52.1 has a known bug which prevents SM cached data from beeing sent.

