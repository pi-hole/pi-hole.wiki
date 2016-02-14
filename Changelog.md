### Change Log
All notable changes to this project will be documented in this file.


#### [Unreleased]
##### Added
- Recap of IP addresses after install. As requested in [#282](../issues/282)
- Install Checks there is at least 25MB of free space before install. [#301](../pull/301)
- 8 new adlist sources added. Bringing default domains blocked to ~155,600.

##### Bugfixes
- '/etc/pihole/.ipv6' file no longer survives reinstall if user opts to no longer use IPv6 mode. [#306](../pull/306)
- fixed error where white/blacklist scripts were not run properly during cron job. [#313](../issues/313)
- fixed divide-by-zero error on `chronometer.sh` after logs were flushed. [#299](../issues/299)
- add `""` around variables passed to `gravity_transport()` function. [#297](../issues/297)

#### [2.5.2] - 2016-02-14