Pi-hole makes use of many commands, and here we will break down those required to administer the program via the Command Line Interface.

| Index | Invocation |
 -------------- | --------------
[Core Script](#pi-hole-core) | `pihole`
[Web Script](#pi-hole-web) | `pihole -a`

---

## Pi-hole Core

| Feature | Invocation |
 -------------- | --------------
[Core](#core-script) | `pihole`
[Whitelisting, Blacklisting and Wildcards](#whitelisting-blacklisting-and-wildcards) | `pihole -w`, `pihole -b`, `pihole -wild` 
[Debugger](#debugger) | `pihole debug`
[Log Flush](#log-flush) | `pihole flush`
[Reconfigure](#reconfigure) | `pihole reconfigure`
[Tail](#tail) | `pihole tail`
[Admin](#admin) | `pihole -a`
[Chronometer](#chronometer) | `pihole chronometer`
[Gravity](#gravity) | `pihole updateGravity`
[Logging](#logging) | `pihole logging`
[Query](#query) | `pihole query`
[Update](#udpate) | `pihole updatePihole`
[Version](#version) | `pihole version`
[Uninstall](#uninstall) | `pihole uninstall`
[Status](#status) | `pihole status`
[Enable & Disable](#enable--disable) | `pihole enable`
[Restart DNS](#restart-dns) | `pihole restartdns`
[Checkout](#checkout) | `pihole checkout`

### Core Script
| | |
 -------------- | --------------
Help Command    | `pihole --help`
Script Location | [`/usr/local/bin/pihole`](https://github.com/pi-hole/pi-hole/blob/master/pihole) 
Example Usage   | `pihole -b advertiser.example.com`

The core script of Pi-hole provides the ability to tie many DNS related functions into a simple and user friendly management system, so that one may easily block unwanted content such as advertisements. For both the Command Line Interface (CLI) and Web Interface, we achieve this through the `pihole` command (this helps minimise code duplication, and allows users to read exactly what's happening using `bash` scripting). This "wrapper" elevates the current user (whether it be your own user account, or `www-data`) using `sudo`, but restricts the elevation to solely what can be called through the wrapper.

### Whitelisting, Blacklisting and Wildcards
| | |
 -------------- | --------------
Help Command    | `pihole -w --help`, `pihole -b --help`, `pihole -wild --help` 
Script Location | [`/opt/pihole/list.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/list.sh)                          
Example Usage   | `pihole -wild example.com example2.net`             

Administrators need to be able to manually add and remove domains for various purposes, and these commands serve that purpose.

* Each domain is validated using regex, to ensure invalid domains and IDNs are not added
* A whitelisted domain gets added or removed from `/etc/pihole/whitelist.txt`
  * `gravity.sh` is then called to restart the DNS server
* A blacklisted domain gets added or removed from `/etc/pihole/blacklist.txt`
  * `gravity.sh` is then called to consolidate an updated copy of `gravity.list`, and the DNS server is reloaded
* A wildcard domain gets added or removed from `/etc/dnsmasq.d/03-pihole-wildcard.conf`
  * `gravity.sh` is then called to consolidate an updated copy of `gravity.list`, and the DNS server is reloaded

### Debugger
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/opt/pihole/piholeDebug.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/piholeDebug.sh)
Example Usage   | `pihole debug`

The Pi-hole debugger will attempt to diagnose any issues, and link to an FAQ with instructions as to how an admin can rectify the issue. Once the debugger has finished, the admin has the option to upload the generated log to the [Pi-hole developers](https://github.com/orgs/pi-hole/teams/debug/members), who can help with diagnosing and rectifying persistent issues.

### Log Flush
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/opt/pihole/piholeLogFlush.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/piholeLogFlush.sh)
Example Usage   | `pihole flush`

When invoked manually, this command will allow you to empty Pi-hole's log, which is located at `/var/log/pihole.log`. The command also serves to rotate the log daily, if the application `logrotate` is installed.

### Reconfigure
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/etc/.pihole/automated install/basic-install.sh`](https://github.com/pi-hole/pi-hole/blob/master/automated%20install/basic-install.sh)
Example Usage   | `pihole reconfigure`

There are times where the administrator will need to repair or reconfigure the Pi-hole installation, which is performed via this command. It will re-run [`basic-install.sh`](https://github.com/pi-hole/pi-hole/blob/master/automated%20install/basic-install.sh):

* Reconfigure will run through the first-time installation prompts, asking for upstream DNS provider, IP protocols, etc
* Repair will retain your existing settings, and will attempt to repair any scripts or dependencies as necessary

### Tail
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/usr/local/bin/pihole`](https://github.com/pi-hole/pi-hole/blob/master/pihole)
Example Usage   | `pihole tail`

This command will allow you to view the live Pi-hole log, granting an admin in-depth visibility of how the DNS server is currently working.

### Admin
| | |
 -------------- | --------------
Help Command    | `pihole -a --help`
Script Location | [`/opt/pihole/webpage.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/webpage.sh)
Example Usage   | `pihole -a -p secretpassword`

Detailed information on this is [found here](#web-script).

### Chronometer
| | |
 -------------- | --------------
Help Command    | `pihole -c --help`
Script Location | [`/opt/pihole/chronometer.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/chronometer.sh)
Example Usage   | `pihole -c -e`

Chronometer allows you to view real-time stats via `ssh` or on an LCD screen attached directly to your hardware. The script is capable of detecting the size of your screen, and adjusting output to try and best suit it. Some of the things it is capable of showing include:

 * Hostname
 * Uptime
 * Task Load
 * CPU Usage
 * RAM Usage
 * HDD Usage
 * LAN Address
 * Pi-hole Status
 * Ads blocked today
 * Recently blocked
 * Top Advertiser
 * Top Domain
 * Top Client
 
### Gravity
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/opt/pihole/gravity.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/gravity.sh)
Example Usage   | `pihole -g`

Gravity is one of the single most important scripts of Pi-hole. It retrieves all specified blocklists, and consolidates them into one unique list for the built-in DNS server to use. It also serves to complete the process of manual whitelisting, blacklisting and wildcard updates.

* It will determine Internet connectivity, and give time for `dnsmasq` to be resolvable on low-end systems if has just been restarted
* It extracts all URLs and domains from `/etc/pihole/adlists.list`
* It runs through each URL, downloading it if the remote file is different from the local version
* It will attempt to parse the file into a domains-only format if necessary
* Lists are merged, comments removed, sorted uniquely and stored as `list.preEventHorizon`
* Whitelisted entries within `/etc/pihole/whitelist.txt` are removed from `list.preEventHorizon` and saved into a temporary file
* Blacklisted, "localhost" and temporary file entries are added as seperate `.list` files
* Gravity cleans up temporary content and reloads the DNS server

When manual whitelisting, blacklisting and wildcard updates are run, downloading of updated blocklist content is skipped.

### Logging
| | |
 -------------- | --------------
Help Command    | `pihole logging --help`
Script Location | [`/usr/local/bin/pihole`](https://github.com/pi-hole/pi-hole/blob/master/pihole) 
Example Usage   | `pihole loggging off`

This command specifies whether the Pi-hole log should be used, by commenting out `log-queries` within `/etc/dnsmasq.d/01-pihole.conf`
 
### Query
| | |
 --------------- | ---------------
Help Command    | `pihole query --help`
Script Location | [`/usr/local/bin/pihole`](https://github.com/pi-hole/pi-hole/blob/master/pihole) 
Example Usage   | `pihole -q -exact -adlist example.domain.com`

This command will query your whitelist, blacklist, wildcards and adlists for a specified domain. Using `idn`, it's capable of converting [Internationalized domain names](https://en.wikipedia.org/wiki/Internationalized_domain_name) into punycode, ensuring that sites with obscure characters can be searched.
 
### Update
| | |
 -------------- | --------------
Help Command    | `pihole update`
Script Location | [`/opt/pihole/update.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/update.sh)
Example Usage   | `pihole -up`

Check Pi-hole Core, Web Interface and FTL repositories to determine what upgrade (if any) is required. It will then automatically update and reinstall if necessary.

### Version
| | |
 --------------- | ---------------
Help Command    | `pihole version`
Script Location | [`/opt/pihole/version.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/version.sh)
Example Usage   | `pihole -v -c`

Shows installed versions of Pi-hole, Web Interface & FTL. Also provides options to configure which details will be printed, such as current version, latest version, hash and subsystem.

### Uninstall
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/etc/.pihole/automated install/uninstall.sh`](https://github.com/pi-hole/pi-hole/blob/master/automated%20install/uninstall.sh)
Example Usage   | `pihole uninstall`

Uninstall Pi-hole from your system, giving the option to remove each dependency individually.

### Status
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/usr/local/bin/pihole`](https://github.com/pi-hole/pi-hole/blob/master/pihole) 
Example Usage   | `pihole status`

Display the running status of Pi-hole's DNS and blocking services.

### Enable & Disable
| | |
 -------------- | --------------
Help Command    | `pihole disable --help`
Script Location | [`/usr/local/bin/pihole`](https://github.com/pi-hole/pi-hole/blob/master/pihole) 
Example Usage   | `pihole disable 5m`

Toggle Pi-hole's ability to block unwanted domains. The disable option has the ability to set a specified time before blocking is automatically re-enabled.

### Restart DNS
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/usr/local/bin/pihole`](https://github.com/pi-hole/pi-hole/blob/master/pihole) 
Example Usage   | `pihole restartdns`

Restart Pi-hole's DNS service.

### Checkout
| | |
 -------------- | --------------
Help Command    | `pihole checkout --help`
Script Location | [`/opt/pihole/piholeCheckout.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/piholeCheckout.sh) 
Example Usage   | `pihole checkout dev`

Switch Pi-hole subsystems to a different GitHub branch. An admin can specify repositories (core/web/ftl) as well as branches (master/dev/etc).

---

## Pi-hole Web

| Feature | Invocation |
 -------------- | --------------
[Web Script](#Web-script) | `pihole -a`
[Password](#password) | `pihole -a password` 
[Temperature Unit](#temperature-unit) | `pihole -a celsius`, `pihole -a fahrenheit`, `pihole -a kelvin`
[Host Record](#host-record) | `pihole -a hostrecord`
[Email Address](#email-address) | `pihole -a email`
[Interface](#interface) | `pihole -a interface`

### Web Script
| | |
 -------------- | --------------
Help Command    | `pihole -a --help`
Script Location | [`/opt/pihole/webpage.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/webpage.sh)
Example Usage   | `pihole -a -p secretpassword`

Set options for the Web Interface. This script is used to tie in all Web Interface features which are not already covered by the [Core Script](#core-script).

### Password
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/opt/pihole/webpage.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/webpage.sh)
Example Usage   | `pihole -a -p secretpassword`

Set Web Interface password. Password can be entered as an option (e.g: `pihole -a -p secretpassword`), or seperately as to not display on screen (e.g: `pihole -a -p`).

### Temperature Unit
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/opt/pihole/webpage.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/webpage.sh)
Example Usage   | `pihole -a -c`

Set specified temperature unit as preferred type. Will affect the Web Interface, as well as Chronometer.

### Host Record
| | |
 -------------- | --------------
Help Command    | `pihole -a hostrecord --help`
Script Location | [`/opt/pihole/webpage.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/webpage.sh)
Example Usage   | `pihole -a hostrecord home.domain.com 192.168.1.1`

Add A & AAAA records to the DNS, to be associated with an IPv4/IPv6 address.

### Email Address
| | |
 -------------- | --------------
Help Command    | N/A
Script Location | [`/opt/pihole/webpage.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/webpage.sh)
Example Usage   | `pihole -a email admin@domain.com`

Set an administrative contact address for the Block Page. If a user comes across the Block Page, this feature will allow them to contact an administrator over the matter.

### Interface
| | |
 -------------- | --------------
Help Command    | `pihole -a interface --help`
Script Location | [`/opt/pihole/webpage.sh`](https://github.com/pi-hole/pi-hole/blob/master/advanced/Scripts/webpage.sh)
Example Usage   | `pihole -a interface local`

Specify interface listening behavior for `dnsmasq`, potentially allowing an admin to run an open DNS resolver.
