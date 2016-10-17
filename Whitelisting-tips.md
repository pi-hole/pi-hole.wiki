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

##Jackbox.TV##
Jackbox.tv will not load unless you whitelist google-analytics
    
    pihole -w www.google-analytics.com
    pihole -w ssl.google-analytics.com

##Xbox One/Windows 10 Store Downloads##

    pihole -w dl.delivery.mp.microsoft.com
    pihole -w geo-prod.do.dsp.mp.microsoft.com
