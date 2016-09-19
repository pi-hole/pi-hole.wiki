#### New common script for all pihole functions

In v2.6, you may notice a few changes in the way scripts are run. From now on, everything will be wrapped into a single command (`pihole`) The scripts will work the same as before, however they must be prefaced with `pihole` and no longer need to be completed with `.sh`.

The new `pihole` script has an autocomplete function, just press tab after writing `pihole ` to see the available options! (You will need to log out of your ssh session and log back in again for this to work) 

Usage of this command can be seen by running `pihole -h`:

``` bash
::: Usage: pihole [options]
::: Add -h after -w (whitelist), -b (blacklist), or -c (chronometer) for more information on usage"
::: -b, blacklist Blacklist domains"
::: -c, chronometer Calculates stats and displays to an LCD"
::: Control all PiHole specific functions!"
::: -d, debug Start a debugging session if having trouble"
::: -f, flush Flush the pihole.log file"
::: -g, updateGravity Update the list of ad-serving domains"
::: -h, help Show this help dialog"
::: Options:"
::: -q, query Query the adlists for a specific domain"
::: -s, setupLCD Automatically configures the Pi to use the 2.8 LCD screen to display stats on it"
::: -ud, updateDashboard Update the web dashboard manually"
::: uninstall Uninstall Pi-Hole from your system :(!"
::: -up, updatePihole Update Pi-hole"
::: Usage: pihole [options]"
::: -v, version Show current versions"
::: -w, whitelist Whitelist domains"
```