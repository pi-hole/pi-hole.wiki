Full article: https://github.com/pi-hole/pi-hole/wiki/Pi-hole---OpenVPN-server

### Optional: Firewall configuration (using iptables)
If your server is visible to the world, you will want prevent port 53/80 from being accessible from the global Internet. You will want be only able to connect to your Pi-hole from within the VPN.

Using `iptables`: First, verify that there is no rule that explicitly accepts `http` requests
```
sudo iptables -L --line-numbers
```

If you get something like
<pre>
Chain INPUT (policy ACCEPT)
num  target     prot opt source               destination         
<b>1    ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:http</b>
2    ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:domain
3    ACCEPT     udp  --  anywhere             anywhere             udp dpt:domain

Chain FORWARD (policy ACCEPT)
num  target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
num  target     prot opt source               destination         
</pre>
you have to first explicitly delete the first INPUT rule using:
```
sudo iptables -D INPUT 1
```

We recommend that you empty out the firewall so you have full control over its setup.

You can add an explicit rule that allows access from within the VPN
```
sudo iptables -A INPUT -i tun0 -p tcp --destination-port 53 -j ACCEPT
sudo iptables -A INPUT -i tun0 -p tcp --destination-port 80 -j ACCEPT
sudo iptables -A INPUT -i tun0 -p udp --destination-port 53 -j ACCEPT
sudo iptables -A INPUT -i tun0 -p udp --destination-port 80 -j ACCEPT
```
and enable SSH access from anywhere
```
sudo iptables -A INPUT -p tcp --destination-port 22 -j ACCEPT
```

The next crucial setting is to explicitly allow TCP/IP to do "three way handshakes":
```
sudo iptables -I INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
```

Also, we want to allow any loopback traffic, i.e. the Pi is allowed to talk to itself without any limitations using `127.0.0.0/8`:
```
sudo iptables -I INPUT -i lo -j ACCEPT
```

Finally, prevent access from anywhere else (i.e. if no rule has matched up to this point):
```
sudo iptables -P INPUT DROP
```

Your configuration should look like
<pre>
sudo iptables -L -v --line-numbers
Chain INPUT (<b>policy DROP</b> ...)
num   pkts bytes target     prot opt in     out     source               destination         
1        0     0 ACCEPT     all  --  lo     any     anywhere             anywhere
2        0     0 ACCEPT     tcp  --  <b>tun0</b>   any     anywhere             anywhere             tcp dpt:domain
3        0     0 ACCEPT     tcp  --  <b>tun0</b>   any     anywhere             anywhere             tcp dpt:http
4        0     0 ACCEPT     udp  --  <b>tun0</b>   any     anywhere             anywhere             udp dpt:domain
5        0     0 ACCEPT     udp  --  <b>tun0</b>   any     anywhere             anywhere             udp dpt:http
6        0     0 ACCEPT     all  --  <b>any</b>    any     anywhere             anywhere             state RELATED,ESTABLISHED

Chain FORWARD (policy ACCEPT ...)
num   pkts bytes target     prot opt in     out     source               destination         

Chain OUTPUT (policy ACCEPT ...)
num   pkts bytes target     prot opt in     out     source               destination
</pre>
while there might be other rules in your table. Note that the order of the list entries matters!


Optional: If you want to allow access to the Pi-hole from within the VPN *and* from the local network, you will have to explicitly allow your local network as well (assuming the local network is within the address space 192.168.**178**.1 - 192.168.**178**.254):
<pre>
sudo iptables -A INPUT -s 192.168.<b>178</b>.0/24 -p tcp --destination-port 53 -j ACCEPT
sudo iptables -A INPUT -s 192.168.<b>178</b>.0/24 -p tcp --destination-port 80 -j ACCEPT
sudo iptables -A INPUT -s 192.168.<b>178</b>.0/24 -p udp --destination-port 53 -j ACCEPT
sudo iptables -A INPUT -s 192.168.<b>178</b>.0/24 -p udp --destination-port 80 -j ACCEPT
sudo iptables -A INPUT -s 192.168.<b>178</b>.0/24 -p tcp --destination-port 22 -j ACCEPT
</pre>
See also [this](https://discourse.pi-hole.net/t/pihole-vpn-with-iptables/2384) thread on Discourse.

---
### Optional: IPv6

Note that you will have to repeat the firewall setup using `ip6tables` if your server is also reachable via IPv6:

```
sudo ip6tables -A INPUT -i tun0 -p tcp --destination-port 53 -j ACCEPT
sudo ip6tables -A INPUT -i tun0 -p tcp --destination-port 80 -j ACCEPT
sudo ip6tables -A INPUT -i tun0 -p udp --destination-port 53 -j ACCEPT
sudo ip6tables -A INPUT -i tun0 -p udp --destination-port 80 -j ACCEPT
sudo ip6tables -A INPUT -i tun0 -p udp --destination-port 22 -j ACCEPT
sudo ip6tables -I INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo ip6tables -I INPUT -i lo -j ACCEPT
sudo ip6tables -P INPUT DROP
```

```
sudo ip6tables -L -v
Chain INPUT (policy DROP 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         
    0     0 ACCEPT     all      lo     any     anywhere             anywhere            
    0     0 ACCEPT     all      any    any     anywhere             anywhere             state RELATED,ESTABLISHED
    0     0 ACCEPT     tcp      tun0   any     anywhere             anywhere             tcp dpt:domain
    0     0 ACCEPT     tcp      tun0   any     anywhere             anywhere             tcp dpt:http
    0     0 ACCEPT     udp      tun0   any     anywhere             anywhere             udp dpt:domain
    0     0 ACCEPT     udp      tun0   any     anywhere             anywhere             udp dpt:http
    0     0 ACCEPT     udp      tun0   any     anywhere             anywhere             udp dpt:ssh

Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination
```

This does not include the optionally set local network configuration.