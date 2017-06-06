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

---

If you don't run in a home environment (with devices protected and shielded by a router), but in a datacenter, your Pi-hole web interface and DNS server may still be available from the public Internet. If this is the case, we strongly advise to continue with our [detailed instructions on how to configure your Firewall](https://github.com/pi-hole/pi-hole/wiki/OpenVPN-server:-Firewall-configuration-(using-iptables)).

Otherwise (or afterwards), you may want to [configure your client devices](https://github.com/pi-hole/pi-hole/wiki/OpenVPN-server:-Connect-from-a-client) now.

---

### Optional: Set up DDNS host name
If you operate your Pi-hole + OpenVPN at home, it is very likely that you are sitting behind a NAT / dynamically changing IP address. In this case, you should set up a dynamic DNS record, which allows you to reach your server. You can exchange the address that has been configured during the setup of OpenVPN like this:
```
sudo nano /etc/openvpn/client-common.txt
```
Look for the `remote` line and adjust it accordingly (remove IP address, add host name), e.g.
```
remote home.mydomain.de 1194
```
This change has to be repeated in each client config file (`*.conf`) that you have been created up till now.

If you have set up a DDNS domain for your IP address, you will likely need to add a host-record to Pi-hole's settings. If you don't do this, clients (like the Android OpenVPN client) will not able to connect to the VPN server when *inside the internal network* (while it will work from outside).

```plain
pi@raspberrypi:~# pihole -a hostrecord home.mydomain.de 192.168.1.10
Setting host record for home.mydomain.de -> 192.168.1.10
```
Afterwards, the client will be able to connect to the VPN server both from inside and outside you local network.