# Whitelisting Tips #
List any tips you've discovered on how to whitelist a particular website.

## Target's Weekly Ads ##
My wife has to check Target's weekly ads each Sunday morning.

     pihole -w weeklyad.target.com
     pihole -w m.weeklyad.target.com
     pihole -w weeklyad.target.com.edgesuite.net

## Spotify ##
The Spotify app for iOS will stop functioning unless it's web service counterpart is whitelisted.

    pihole -w spclient.wg.spotify.com



