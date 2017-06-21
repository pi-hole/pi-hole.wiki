Full article: https://github.com/pi-hole/pi-hole/wiki/Pi-hole---OpenVPN-server

### Install OpenVPN server
Using the quick OpenVPN "road warrior" installer. It should be fine using the suggested defaults if you have no special needs:
```bash
wget https://git.io/vpn -O openvpn-install.sh
sudo bash openvpn-install.sh
```
It has been shown to be advantageous to use protocol TCP for the VPN.

---
### Install Pi-hole
Chose `tun0` as networking interface. If `tun0` isn't available, the installation of the OpenVPN server failed.
```bash
curl -sSL https://install.pi-hole.net | bash
```

---

After you installed OpenVPN and Pi-hole you should continue with [configuring OpenVPN to use the Pi-hole DNS server](https://github.com/pi-hole/pi-hole/wiki/OpenVPN-server:-Setup-OpenVPN-server)!