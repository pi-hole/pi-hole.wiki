Full article: https://github.com/pi-hole/pi-hole/wiki/Pi-hole---OpenVPN-server

## Setup OpenVPN server
### Configure DNS server setttings
to use your Pi-hole as DNS server

First, get the IP of your `tun0` interface:
```
ifconfig tun0 | grep 'inet addr'
```
In my case this returns 
<pre>
<b>inet addr:10.8.0.1</b>  P-t-P:10.8.0.1  Mask:255.255.255.0
</pre>

Afterwards, change your settings in `/etc/openvpn/server.conf` from
```
push "dhcp-option DNS 8.8.8.8"
```
to
<pre>
push "dhcp-option DNS <b>10.8.0.1</b>"
</pre>
(where you might have to replace the IP if you found something different in the previous step)

Finally, restart your OpenVPN server.
```
sudo service openvpn restart
```

### Configure NAT redirection

If you have set up a DDNS domain for your IP address, you will need to add a host-record to Pi-hole's settings. If you don't do this, clients (like the Android OpenVPN client) will not able to connect to the VPN server when *inside the internal network* (while it will work from outside).

```plain
pi@raspberrypi:~# pihole -a hostrecord home.mydomain.de 192.168.1.10
Setting host record for home.mydomain.de -> 192.168.1.10
```
Afterwards, the client will be able to connect to the VPN server both from inside and outside you local network.