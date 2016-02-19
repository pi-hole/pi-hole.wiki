By default, when `gravity.sh` pulls in lists of domains to block we combine several lists, which are listed in `/etc/pihole/adlists.default`:
```
https://adaway.org/hosts.txt
http://adblock.gjtech.net/?format=unix-hosts
http://hosts-file.net/ad_servers.txt
http://www.malwaredomainlist.com/hostslist/hosts.txt
http://pgl.yoyo.org/adservers/serverlist.php?
http://someonewhocares.org/hosts/hosts
http://winhelp2002.mvps.org/hosts.txt
http://mirror1.malwaredomains.com/files/justdomains
https://hosts.neocities.org/
http://sysctl.org/cameleon/hosts
https://zeustracker.abuse.ch/blocklist.php?download=domainblocklist
https://s3.amazonaws.com/lists.disconnect.me/simple_tracking.txt
https://s3.amazonaws.com/lists.disconnect.me/simple_ad.txt
http://optimate.dl.sourceforge.net/project/adzhosts/HOSTS.txt
https://raw.githubusercontent.com/quidsup/notrack/master/trackers.txt
```

There are many block-lists available on the Internet, and we have not tried and tested them all, but we have found the above listed to be reliable. 

If you wish to remove any of these lists, or add your own on top, then make a copy of `adlists.default` and call it `adlists.list`. This will tell `gravity.sh` that you are using a custom list, and not the defaults.

To do this, use the following commands:

`cp /etc/pihole/adlists.default /etc/pihole/adlists.list` (to make a copy)

`nano /etc/pihole/adlists.list` (to make changes to `adlists.list`)

#### Tested, but iffy.
* `http://adblock.mahakala.is/` (Be warned, they have been known to block a lot of legitimate sites, including the entire `.com` range...)
* `http://securemecca.com/Downloads/hosts.txt` - Blocks sites of a more adult nature (porn, gambling etc). We're not about content filtering, but the list may be of use to some.

#### Will need additional parsing logic
* `http://jansal.googlecode.com/svn/trunk/adblock/hosts`
* `http://www.sa-blacklist.stearns.org/sa-blacklist/sa-blacklist.current`
* `https://easylist-downloads.adblockplus.org/malwaredomains_full.txt`
* `https://easylist-downloads.adblockplus.org/easyprivacy.txt`
* `https://easylist-downloads.adblockplus.org/easylist.txt`
* `https://easylist-downloads.adblockplus.org/fanboy-annoyance.txt`
* `http://www.fanboy.co.nz/adblock/opera/urlfilter.ini`
* `http://www.fanboy.co.nz/adblock/fanboy-tracking.txt`

#### Untested
* `https://raw.githubusercontent.com/reek/anti-adblock-killer/master/anti-adblock-killer-filters.txt`
* `http://spam404bl.com/spam404scamlist.txt`
* `http://malwaredomains.lehigh.edu/files/domains.txt`
* `https://raw.githubusercontent.com/crazy-max/HostsWindowsBlocker/master/hosts.txt` (Windows 10 telemetry list)