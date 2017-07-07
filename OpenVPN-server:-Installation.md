Full article: https://github.com/pi-hole/pi-hole/wiki/Pi-hole---OpenVPN-server

### Install OpenVPN server
Using the quick OpenVPN "road warrior" installer. It should be fine using the suggested defaults if you have no special needs:
```bash
wget https://git.io/vpn -O openvpn-install.sh
sudo bash openvpn-install.sh
```
It will ask you a few questions before starting the setup:

1. IPv4 address: Your Pi's IP Address

2. What port do you want OpenVPN listening to?
      1) UDP (Recommended) 2) TCP
      It has been shown to be advantageous to use protocol TCP for the VPN

3. DNS to use with the VPN
      Use your PiHole's DNS (Current system resolvers)

4. Looks like your server is behind a NAT!

If your server is NATed (e.g. LowEndSpirit), I need to know the external IP
If that's not the case, just ignore this and leave the next field blank
External IP: Provide your External IP
      
---
### Install Pi-hole
```bash
curl -sSL https://install.pi-hole.net | bash
```
During the install, choose `tun0` as networking interface .  If `tun0` isn't available, the installation of the OpenVPN server failed.


---

After you installed OpenVPN and Pi-hole you should continue with [configuring OpenVPN to use the Pi-hole DNS server](https://github.com/pi-hole/pi-hole/wiki/OpenVPN-server:-Setup-OpenVPN-server)!