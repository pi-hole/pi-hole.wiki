This can probably replace the DNSCrypt page, but leaving it for archive purposes until dnscrypt-proxy 2.0 instructions are fully fledged out. 

# DNSCrypt-Proxy 2.0

[DNSCrypt-Proxy 2.0](https://github.com/jedisct1/dnscrypt-proxy) by jedisct1 drastically simplifies configuration and installation. There are pre-built binaries as well. The main configuration options are now centralized in a .toml file. Server selection and server updates are handled automatically.

## Step 1: Install DNSCrypt-Proxy

* `cd /opt`: Move to /opt directory. This is where we will place the dnscrypt-proxy files.
* Download [latest](https://github.com/jedisct1/dnscrypt-proxy/releases/latest) pre-built binary. I'm using Pi-Hole on ARM architecture, so I used `linux_arm`. Replace with your system architecture.
* `tar -xf dnscrypt-proxy-linux_arm64-2.0.8.tar.gz`: Extract prebuilt binary
* `mv linux-arm64 dnscrypt-proxy`: Rename the extracted folder
* `rm dnscrypt-proxy-linux_arm64-2.0.8.tar.gz`: Remove the archive
* `cd dnscrypt-proxy`: cd into extracted dir
* `cp example-dnscrypt-proxy.toml dnscrypt-proxy.toml`: Create a configuration file based on the example one
* `sudo nano dnscrypt-proxy.toml`: Edit the toml file. This is where all the fancy configuration happens. 
* Edit port to be something other than `53` (since `53` is being used by Pi-Hole). This is the `listen_addresses` line. Change both IPv4 and IPv6 as desired.
* Edit other settings as desired. I set `require_dnssec` to be `true`. There are a lot of other options, but server selection and more is already done. If you want to specify the server(s) you want to use, look at [this site](https://dnscrypt.info/public-servers).
* `./dnscrypt-proxy -service install`: install dnscrypt-proxy service
* `./dnscrypt-proxy -service start`: start the new service

You can see dnscrypt-proxy 2.0 installation instructions on the [wiki](https://github.com/jedisct1/dnscrypt-proxy/wiki/installation).

**Warning** I did not set `dnscrypt-proxy` to run as non-root user yet.

There are instructions on the [wiki](https://github.com/jedisct1/dnscrypt-proxy/wiki/installation#running-it-as-a-non-root-user-on-linux)
* `sudo setcap cap_net_bind_service=+pe dnscrypt-proxy`

Also see the [wiki](https://github.com/jedisct1/dnscrypt-proxy/wiki/DNS-server-sources) for details on DNS server sources.

## Step 2: Modify Pi-Hole

These instructions are the [same](https://github.com/pi-hole/pi-hole/wiki/DNSCrypt#change-your-dnsmasq-config), but will copy them here. 

* `sudo nano /etc/dnsmasq.d/02-dnscrypt.conf`: Create new or edit existing conf. 
* Change `server=<IP>#<port>` where `dnscrypt-proxy` is running. For example, my `.toml` file is `listen_addresses = ['127.0.0.1:54', '[::1]:54']`, so edit the conf file to be `server=127.0.0.1#54`
* `sudo nano /etc/pihole/setupVars.conf`: Edit setupVars.conf.
* Comment out `#PIHOLE_DNS#=` lines.
* `sudo nano /etc/dnsmasq.d/01-pihole.conf`
* Comment out `#server=...` lines
* `sudo service dnsmasq restart`: restart dnsmasq

**NOTE** The changes to `/etc/pihole/setupVars.conf` and `/etc/dnsmasq.d/01-pihole.conf` may potentially block off DNSCrypt from reaching an external authoritative DNS server.

A workaround is to set one server in `setupVars.conf` and `01-pihole.conf` to use the IP address of an authoritative server on the net.

This was noted in one case on an AT&T U-verse connection when attempting to use Cloudflare's DNSCrypt service at 1.1.1.1.

For example (fixing Cloudflare's 4/1 service):
`PIHOLE_DNS1=1.0.0.1`
`server=1.0.0.1`

This allows Pi-Hole to bypass [AT&T's block on the 1.1.1.1 IP](https://blog.cloudflare.com/fixing-reachability-to-1-1-1-1-globally/) address and use Cloudflare's 4/1 service to properly authenticate requests.

## Test DNSCrypt

Use the built-in client:

```sh
./dnscrypt-proxy -resolve google.com
```

This will display the resolver you are currently using.

* [Test site](https://dnssec.vs.uni-due.de/)  
* [Test site](https://www.dnsleaktest.com/) -- Note that the output of this test is not enough to confirm the absence of leaks. In particular, Cisco and Google will transparently send a copy of your **real** network address to companies they partner with (edns-clientsubnet mechanism).

There are more links on the first test site as well.