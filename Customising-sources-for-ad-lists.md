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

There are [many block-lists available on the Internet](https://pi-hole.net/faq/how-do-i-add-another-domain-source-list-to-the-pi-hole/), and we have not tried and tested them all, but we have found the above listed to be reliable. 

One such list is `http://adblock.mahakala.is/`, though be warned, they have been known to block a lot of legitimate sites, including the entire `.com` range...

If you wish to remove any of these lists, or add your own on top, then make a copy of `adlists.default` and call it `adlists.list`. This will tell `gravity.sh` that you are using a custom list, and not the defaults.

To do this, use the following commands:

`cp /etc/pihole/adlists.default /etc/pihole/adlists.list` (to make a copy)

`nano /etc/pihole/adlists.list` (to make changes to `adlists.list`)

You may need to customize the list by following the instructions [here]((https://pi-hole.net/faq/how-do-i-add-another-domain-source-list-to-the-pi-hole/).