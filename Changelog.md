#### [Unreleased]
##### Changes
- We no longer stop dnsmasq during install, instead we just restart it at the end of the script. Should fix issues raised in [#218](../issues/218)

##### Bugfixes
- Fixed [#322](../issues/322) - thanks to [CDeeRON](https://github.com/cdeeron)
- Fixed [#304](../issues/304) - thanks to [fayetted](https://github.com/fayetted)

#### [2.5.2] - 2016-02-14
##### Added
- Recap of IP addresses after install. As requested in [#282](../issues/282)
- Install Checks there is at least 25MB of free space before install. [#301](../pull/301)
- 8 new adlist sources added. Bringing default domains blocked to ~155,600.

##### Bugfixes
- '/etc/pihole/.ipv6' file no longer survives reinstall if user opts to no longer use IPv6 mode. [#306](../pull/306)
- fixed error where white/blacklist scripts were not run properly during cron job. [#313](../issues/313)
- fixed divide-by-zero error on `chronometer.sh` after logs were flushed. [#299](../issues/299)
- add `""` around variables passed to `gravity_transport()` function. [#297](../issues/297)

#### [2.5.1 and below]
- To do. 