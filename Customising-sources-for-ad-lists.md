# Pi-hole's Default Block Lists
By default, when `gravity.sh` pulls in lists of domains to block, we combine several lists, which are defined in `/etc/pihole/adlists.default`:
```
https://adaway.org/hosts.txt
http://adblock.gjtech.net/?format=unix-hosts
http://hosts-file.net/ad_servers.txt
http://www.malwaredomainlist.com/hostslist/hosts.txt
http://pgl.yoyo.org/adservers/serverlist.php?
http://someonewhocares.org/hosts/hosts
http://winhelp2002.mvps.org/hosts.txt
http://mirror1.malwaredomains.com/files/justdomains
http://sysctl.org/cameleon/hosts
https://zeustracker.abuse.ch/blocklist.php?download=domainblocklist
https://s3.amazonaws.com/lists.disconnect.me/simple_tracking.txt
https://s3.amazonaws.com/lists.disconnect.me/simple_ad.txt
https://raw.githubusercontent.com/quidsup/notrack/master/trackers.txt
```

# Using Non-default Block Lists
There are many block-lists available on the Internet, and we have not tried and tested them all, but we have found the above listed to be reliable for most users.  We store these lists in `/etc/pihole/adlists.default`.

## Adding Or Removing Your Own List(s)

If you create `/etc/pihole/adlists.list` with a list of your own sources (one URL per line), `gravity.sh` will ignore Pi-hole's default lists and use the ones you have defined.  To do this, copy the file, and then edit it by adding and/or removing your own sources:

```
cp /etc/pihole/adlists.default /etc/pihole/adlists.list
nano /etc/pihole/adlists.list
```
### Block More Than Advertisements

By using alternate lists, you have the ability to block tracking sites, malware domains, known spam servers, and more.

# Alternative Sources To Try
## These Lists Have Been Tested But Have Some Caveats
* `http://adblock.mahakala.is/` (Be warned, they have been known to block a lot of legitimate sites, including `apple.com`, `micorosft.com`, and even the entire `.com` range...)
* `http://securemecca.com/Downloads/hosts.txt` - Blocks sites of a more adult nature (porn, gambling, etc.). We're not about content filtering, but the list may be of use to some.
* `http://optimate.dl.sourceforge.net/project/adzhosts/HOSTS.txt` Has been known to block genuine sites. Including jquery CDNs and Microsoft Windows Update

## These Lists Will Need Additional Parsing Logic
The lists below are not in standard hosts format.  Since Pi-hole blocks ads at the DNS level, **just** the domain name needs to be extracted from the lists.  To do this, you will likely need to use `sed` and `awk` to parse down to get just the domain names.
* `http://jansal.googlecode.com/svn/trunk/adblock/hosts`
* `http://www.sa-blacklist.stearns.org/sa-blacklist/sa-blacklist.current`
* `https://easylist-downloads.adblockplus.org/malwaredomains_full.txt`
* `https://easylist-downloads.adblockplus.org/easyprivacy.txt`
* `https://easylist-downloads.adblockplus.org/easylist.txt`
* `https://easylist-downloads.adblockplus.org/fanboy-annoyance.txt`
* `http://www.fanboy.co.nz/adblock/opera/urlfilter.ini`
* `http://www.fanboy.co.nz/adblock/fanboy-tracking.txt`

### How To Parse A List To Get Just The Domain

Image you found a list you want to use, but it is formatted with a bunch of extra characters:

```
||unlimited-hacks.net^
||pakcircles.com^
||cracksplay.com^
||fbgamecheatz.info^
||linkz.it^
```

You can use `sed` and/or `awk` (or other commands) to remove the extra characters to get just the domain name.  It helps to be familiar with scripting, but if you wanted to parse down the list above, you could do something like this:
```
curl -s http://some.list | sed 's/^||//'
```
This would remove the two pipes at the beginning of the lines, so your list would then look like this:
```
unlimited-hacks.net^
pakcircles.com^
cracksplay.com^
fbgamecheatz.info^
linkz.it^
```
Then, you could use `sed` again, or even something like `cut`.  Since the domains won't have a carat in the name, you can use it as a delimiter with the `cut` command to display only the domain name.
```
curl -s http://some.list | sed 's/^||//' | cut -d'^' -f-1
```
Which leaves you with just the domain names:
```
unlimited-hacks.net
pakcircles.com
cracksplay.com
fbgamecheatz.info
linkz.it
```
There is more than one way to parse the list down and there is no right way, however, some methods are faster.  If you can combine most of your parsing into a single `awk` command, it can process a large list much faster.  For each `|` that you use in the command, you are slowing down the processing as it is running in another subshell.

## These Lists Are Untested
* `https://raw.githubusercontent.com/reek/anti-adblock-killer/master/anti-adblock-killer-filters.txt`
* `http://spam404bl.com/spam404scamlist.txt`
* `http://malwaredomains.lehigh.edu/files/domains.txt`
* `https://raw.githubusercontent.com/crazy-max/HostsWindowsBlocker/master/hosts.txt` ([Windows 10 telemetry list](https://github.com/pi-hole/pi-hole/issues/334))