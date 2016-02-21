Many frequently Asked Questions (and their answers) can be found at [pi-hole.net/help](http://pi-hole.net/help). Here are some items that have been asked (and answered) earlier on github.

### Windows thinks there is no internet connection, but there is one. [#315](https://github.com/pi-hole/pi-hole/issues/315)

In the recent releases of some of the adlists the `www.msftncsi.com` is blacklisted. Windows uses this domain to determine its network connectivity. Even though this does not affect the actual internet connection, it can be helpfull to fix this in order to allow Windows to see this aswell.

You can either whitelist this domain using: `whitelist.sh msftncsi.com www.msftncsi.com` or follow the instrucions [here](https://github.com/pi-hole/pi-hole/wiki/Customising-sources-for-ad-lists) to customise the adlists.