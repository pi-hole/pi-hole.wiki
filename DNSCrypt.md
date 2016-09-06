## DNSCrypt on PiHole (beta version! WIP!)

***

Follow these steps to install and enable DNSCrypt on your Pihole installation. Read more about DNSCrypt here: [DNSCrypt](http://dnscrypt.org).

Please note that your Pihole will stop working during the installation so keep that in mind if there are other users on your network using the Pihole.

At the time of writing the latest version dnscrypt-proxy is 1.7.0 but that may change, please edit the commands according to version.

Credit goes to [http://rpinow.tumblr.com/post/118887639037/dnscrypt-on-osmc](http://rpinow.tumblr.com/post/118887639037/dnscrypt-on-osmc) for the original guide which I based this on. Thanks, couldn't have done it without you!

Please note, I take no responsibility for any breakage or corruption of your Pihole installation when following this guide.

***

### Install necessary system packages and reboot

    sudo apt-get update
    sudo apt-get -y install build-essential tcpdump dnsutils libsodium-dev
    sudo apt-get -y install locate bash-completion
    sudo reboot

**Build DNSCrypt from the sources**

    mkdir -p dnsproxy
    cd dnsproxy
    wget http://download.dnscrypt.org/dnscrypt-proxy/dnscrypt-proxy-1.7.0.tar.gz
    tar -xf dnscrypt-proxy-1.7.0.tar.gz
    cd dnscrypt-proxy-1.7.0
    sudo ldconfig
    ./configure
    make
    sudo make install

***

### Configure the system

**Preparing resolv.conf: (not needed?)**

    sudo mv /etc/resolv.conf /etc/resol.conf.ORIG
    sudo nano /etc/resolv.conf

**Then paste and save the following:**

    nameserver 127.0.0.1#40
    nameserver 127.0.0.1#41   (if adding a second resolver)

**Lock resolv.conf file**

    sudo chattr +i /etc/resolv.conf

**Starts DNSProxy in daemon mode automatically**

    sudo nano /etc/systemd/system/multi-user.target.wants/dnscrypt-proxy.service
    sudo nano /etc/systemd/system/multi-user.target.wants/dnscrypt-proxy-backup.service (if adding a second resolver)

**And paste this content:**

    [Unit]
    Description=Secure connection between your computer and DNS resolver
    After=network.target network-online.target
    [Service]
    Type=forking
    Restart=always
    RestartSec=5
    PIDFile=/var/run/dnscrypt-proxy.pid
    ExecStart=/usr/local/sbin/dnscrypt-proxy --daemonize \
    -a 127.0.0.1:40 \
    -R dnscrypt.eu-dk \
    -E \
    --edns-payload-size=4096 \
    -p /var/run/dnscrypt-proxy.pid
    [Install]
    WantedBy=multi-user.target

Change the port to 41 and use a different resolver on the backup

**Then reboot the RPI**

`sudo reboot`

***

### Test DNSCrypt

    sudo journalctl -u dnscrypt-proxy -f
    sudo journalctl -u dnscrypt-proxy-backup -f (....to test backup resolver)

**You should have a similar output:**

    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [INFO] + DNS Security Extensions are supported
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [INFO] + Provider supposedly doesn't keep logs
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [NOTICE] Starting dnscrypt-proxy 1.7.0
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [INFO] Ephemeral keys enabled - generating a new seed
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [INFO] Done
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [INFO] Server certificate #808464433 received
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [INFO] This certificate is valid
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [INFO] Chosen certificate #808464433 is valid from [2015-09-11] to [2016-09-10]
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [INFO] Server key fingerprint is 164E:1AD6:4356:777D:2019:F2F9:D389:2DDB:BC75:8AF0:9172:8E0C:A874:10C7:3BE8:423B
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [NOTICE] Proxying from 127.0.0.1:40 to 77.66.84.233:443

**The last line is important and should look something like the above!**

For further checks you can run:

`sudo tail -f /var/log/syslog`

***

### Change your DNSMasq config

**Change DNS resolver in DNSMasq config**

    sudo nano /etc/dnsmasq.d/01-pihole.conf

**Edit this section and point to dnscrypt-proxy**

    # Add other name servers here, with domain specs if they are for
    # non-public domains.
    server=127.0.0.1#40
    server=127.0.0.1#41    (if adding a second resolver)

**Reboot your Pihole**

    sudo reboot


***


**Now you should be using encrypted DNS lookups!**

Check these sites to verify opertation:

Verify DNSSec if chosen provider is DNSSec enabled, [Test DNSSec](http://dnssec.vs.uni-due.de/)

Check DNS leaks, [DNS leak test](https://www.dnsleaktest.com/)

***

### Notes on this configuration
I’ve choose as resolver name a DNS located in Denmark (dnscrypt.eu-dk); you can choose a different resolver here:

[DNSCrypt public resolver list](https://github.com/jedisct1/dnscrypt-proxy/blob/master/dnscrypt-resolvers.csv)

The resolver name to use is the one in the first column.

Also, I’ve choose a different local port (40) in order to avoid conflicts with DNSMasq.
