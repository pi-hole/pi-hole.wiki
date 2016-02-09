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
```

There are many block-lists available on the Internet, and we have not tried and tested them all, but we have found the above listed to be reliable. 

If you wish to remove any of these lists, or add your own on top, then make a copy of `adlists.default` and call it `adlists.list`. This will tell `gravity.sh` that you are using a custom list, and not the defaults.

To do this, use the following commands:

`cp /etc/pihole/adlists.default /etc/pihole/adlists.list` (to make a copy)

`nano /etc/pihole/adlists.list` (to make changes to `adlists.list`)


### List Of Sites With Lists To Block
* `http://adblock.mahakala.is/` (Though be warned, they have been known to block a lot of legitimate sites, including the entire `.com` range...)
* `https://hosts.neocities.org/` (This seems to work OK, adds ~9700 domains to the list. Candidate for default list)

Here are a few others that we have found in searches. We haven’t verified if any of these lists are accurate or still updated. So add them to `adlists.list` at your own risk.

* `http://cdn.files.trjlive.com/hosts/hosts-v8.txt`
* `https://s3.amazonaws.com/lists.disconnect.me/simple_tracking.txt`
* `https://s3.amazonaws.com/lists.disconnect.me/simple_ad.txt`
* `https://zeustracker.abuse.ch/blocklist.php?download=domainblocklist`
* `http://sysctl.org/cameleon/hosts`
* `http://securemecca.com/Downloads/hosts.txt`

* `http://tcpdiag.dl.sourceforge.net/project/adzhosts/HOSTS.txt`
* `http://optimate.dl.sourceforge.net/project/adzhosts/HOSTS.txt`
* `http://mirror1.malwaredomains.com/files/justdomains`
* `https://raw.githubusercontent.com/reek/anti-adblock-killer/master/anti-adblock-killer-filters.txt`
* `http://spam404bl.com/spam404scamlist.txt`
* `http://malwaredomains.lehigh.edu/files/domains.txt`
* `http://download.networktoolbox.de/dnsmasq.conf.tail`
* `http://jansal.googlecode.com/svn/trunk/adblock/hosts`
* `http://www.sa-blacklist.stearns.org/sa-blacklist/sa-blacklist.current`
* `https://easylist-downloads.adblockplus.org/malwaredomains_full.txt`
* `https://easylist-downloads.adblockplus.org/easyprivacy.txt`
* `https://easylist-downloads.adblockplus.org/easylist.txt`
* `https://easylist-downloads.adblockplus.org/fanboy-annoyance.txt`
* `http://www.fanboy.co.nz/adblock/opera/urlfilter.ini`
* `http://www.fanboy.co.nz/adblock/fanboy-tracking.txt`