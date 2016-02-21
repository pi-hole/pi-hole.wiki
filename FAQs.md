Many frequently Asked Questions (and their answers) can be found at [pi-hole.net/help](http://pi-hole.net/help). Here are some items that have been asked (and answered) earlier on github.

### Windows thinks there is no internet connection, but there is one. [#315](https://github.com/pi-hole/pi-hole/issues/315)

In the recent releases of some of the adlists the `www.msftncsi.com` is blacklisted. Windows uses this domain to determine its network connectivity. Even though this does not affect the actual internet connection, it can be helpfull to fix this in order to allow Windows to see this aswell.

You can either whitelist this domain using: `whitelist.sh msftncsi.com www.msftncsi.com` or follow the instrucions [here](https://github.com/pi-hole/pi-hole/wiki/Customising-sources-for-ad-lists) to customise the adlists.

### FireFox displays 'Unable to connect' instead of blocking the ad [#303](https://github.com/pi-hole/pi-hole/issues/303)
Certain ad networks use iFrames in order to display their ads. Depending on your adlist selection the pi-hole can block these ads, however in FireFox there is an error displayed (instead of a whitespace). This can make it look like something broke.  To fix this you can use a FireFox extention called uBlock, which can be used to hide those elements. You can find this extenion on the [uBlock github page](https://github.com/gorhill/uBlock)