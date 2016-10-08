## DNSCrypt on PiHole

***

Follow these steps to install and enable DNSCrypt on your Pihole installation. Read more about DNSCrypt here: [DNSCrypt](http://dnscrypt.org).

Please note that your Pihole will stop working during the installation so keep that in mind if there are other users on your network using the Pihole.

At the time of writing the latest version dnscrypt-proxy is 1.7.0 but that may change, please edit the commands according to version.

Please note, I take no responsibility for any breakage or corruption of your Pihole installation when following this guide.

***

### Install necessary system packages and reboot

    sudo apt-get update
    sudo apt-get -y install build-essential tcpdump dnsutils libsodium-dev
    sudo apt-get -y install locate bash-completion libsystemd-dev

**Build DNSCrypt from the sources**

    mkdir -p dnsproxy
    cd dnsproxy
    wget http://download.dnscrypt.org/dnscrypt-proxy/dnscrypt-proxy-1.7.0.tar.gz
    tar -xf dnscrypt-proxy-1.7.0.tar.gz
    cd dnscrypt-proxy-1.7.0
    sudo ldconfig
    ./configure --with-systemd
    make
    sudo make install

***

### Configure the system

**Add a dnscrypt user so the DNSCrypt-Proxy won't run as root**

    sudo useradd -r -d /var/dnscrypt -m -s /sbin/nologin dnscrypt


**Starts DNSProxy in daemon mode automatically**

    The following 2 files are now located in the dnscrypt-proxy-1.7.0 folder (--with-systemd):
    dnscrypt-proxy.service and dnscrypt-proxy.socket

    This eases the creation of the service because now systemd takes care of creating the sockets,
    which avoids long shutdown times if a wrong pid was set etc pp.
    [DNSCrypt-Proxy using systemd](https://github.com/jedisct1/dnscrypt-proxy/blob/master/README.markdown#running-dnscrypt-proxy-using-systemd)

    First take a look at the [DNSCrypt public resolver list](https://github.com/jedisct1/dnscrypt-proxy/blob/master/dnscrypt-resolvers.csv)
    and select which resolvers you want to use. (Nearby Location, No Logging etc.)

    In this example I will be using the [DNSCrypt.eu](https://dnscrypt.eu) servers, but feel free to use any servers that suite best for you.
    - dnscrypt.eu-dk
    - dnscrypt.eu-nl
    as well as
    - dnscrypt.eu-dk-ipv6
    - dnscrypt.eu-nl-ipv6
    for IPv6 connections.

    Then just simply copy the dnscrypt-proxy.socket adding @resolver-name at the end:
    `cp dnscrypt-proxy.socket dnscrypt-proxy@dnscrypt.eu-dk.socket`

    and change the IP from 127.0.0.1:53 to anything from 127.0.0.2 to 127.255.255.254:
    You could as well just change the port (127.0.0.1:53 is used by dnsmasq),
    but with different localhost IPs the Forwarding destinations in the Pi-hole Webinterface is showing each Proxy individually.

    `nano dnscrypt-proxy@dnscrypt.eu-dk.socket`

>     [Unit]
>      Description=dnscrypt-proxy listening socket

>     [Socket]
>      ListenStream=127.10.10.1:41
>      ListenDatagram=127.10.10.1:41

>     [Install]
>      WantedBy=sockets.target

    and for the @dnscrypt.eu-nl server alike (I used 127.10.10.2 and 127.20.20.1/2 for the IPv6 servers)


    To complete the setup we need to alter the dnscrypt-proxy.service as well:
    create a copy of the .service file adding an @ at the end
    cp dnscrypt-proxy.service dnscrypt-proxy@.service

    and edit the file:
    `nano dnscrypt-proxy@.service`
    change Requires=dnscrypt-proxy.socket in line 4 to
>     Requires=dnscrypt-proxy@%i.socket

    and the Also=dnscrypt-proxy.socket in line 9 to
>     Also=dnscrypt-proxy@dnscrypt.eu-dk.socket
>     Also=dnscrypt-proxy@dnscrypt.eu-nl.socket
>     Also=dnscrypt-proxy@dnscrypt.eu-dk-ipv6.socket
>     Also=dnscrypt-proxy@dnscrypt.eu-nl-ipv6.socket

   change Type=simple to
>     Type=notify

   and at the end change
          --resolver-name=\<resolver name\> \
          --user=\<user name to run the service as\>
   to
>         --resolver-name=%i \
>         --user=dnscrypt

   and add a
>     Restart=always

   at the last line


   The resulting file should look like this (dnscrypt-proxy@.service):
>      [Unit]
>       Description=DNSCrypt client proxy
>       Documentation=man:dnscrypt-proxy(8)
>       Requires=dnscrypt-proxy@%i.socket
>       After=network.target
>       Before=nss-lookup.target
>
>      [Install]
>       Also=dnscrypt-proxy@dnscrypt.eu-dk.socket
>       Also=dnscrypt-proxy@dnscrypt.eu-nl.socket
>       Also=dnscrypt-proxy@dnscrypt.eu-dk-ipv6.socket
>       Also=dnscrypt-proxy@dnscrypt.eu-nl-ipv6.socket
>       WantedBy=multi-user.target
>
>      [Service]
>       Type=notify
>       NonBlocking=true
>
>      # Fill in the resolver name with one from dnscrypt-resolvers.csv file
>      # It is also recommended to create a dedicated system user, for example _dnscrypt
>      # Additional features, such as ephemeral keys and plugins, can be enabled here as well
>       ExecStart=/usr/local/sbin/dnscrypt-proxy \
>                --resolver-name=%i \
>                --user=dnscrypt
>
>       Restart=always

   For strengthened security you could add

>                -E \ or --ephemeral-keys \

   between the lines of --resolver-name and --user, but after reading the note at [DNSCrypt.org](https://dnscrypt.org):
>    --ephemeral-keys: improve privacy by using an ephemeral public key for each query. Recommended if you are not using your own server, any the remote server is logging your activity, and your client IP address is frequently changing. Not enabled by default because it may be slow, especially on non-Intel CPUs.

   I for myself decided against it.


**Activate the service**

    copy all related files to the systemd folder:
    `cp ./dnscrypt-proxy@* /lib/systemd/system/`


    and activate it:
    `sudo systemctl enable dnscrypt-proxy@.service`

    the output should look similar as follows:
>    Created symlink from /etc/systemd/system/sockets.target.wants/dnscrypt-proxy@dnscrypt.eu-dk.socket to /lib/systemd/system/dnscrypt-proxy@dnscrypt.eu-dk.socket.
>    Created symlink from /etc/systemd/system/sockets.target.wants/dnscrypt-proxy@dnscrypt.eu-dk-ipv6.socket to /lib/systemd/system/dnscrypt-proxy@dnscrypt.eu-dk-ipv6.socket.
>    Created symlink from /etc/systemd/system/sockets.target.wants/dnscrypt-proxy@dnscrypt.eu-nl.socket to /lib/systemd/system/dnscrypt-proxy@dnscrypt.eu-nl.socket.
>    Created symlink from /etc/systemd/system/sockets.target.wants/dnscrypt-proxy@dnscrypt.eu-nl-ipv6.socket to /lib/systemd/system/dnscrypt-proxy@dnscrypt.eu-nl-ipv6.socket.


    `ps ax | grep dnscrypt`

    should now alread list all 4 proxies running on your Pi:
>    /usr/local/sbin/dnscrypt-proxy --resolver-name=dnscrypt.eu-dk --user=dnscrypt


**Then reboot the RPI**

`sudo reboot`

***

### Test DNSCrypt

    sudo journalctl -u dnscrypt-proxy -f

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
    Feb 26 22:13:43 raspberrypi dnscrypt-proxy[6130]: [NOTICE] Proxying from 127.0.0.2:40 to 77.66.84.233:443

**The last line is important and should look something like the above!**

For further checks you can run:

`sudo tail -f /var/log/syslog`

***

### Change your DNSMasq config

**Change DNS resolver in DNSMasq config**

    sudo nano /etc/dnsmasq.d/02-dnscrypt.conf

**Add this section and point to dnscrypt-proxy**

    # Add other name servers here, with domain specs if they are for
    # non-public domains.
    server=127.10.10.1#41
    server=127.10.10.2#41    (if adding a second resolver)
    server=127.20.20.1#41    (if you are using the IPv6 ones as well)
    server=127.20.20.2#41  

    edit
    sudo nano /etc/pihole/setupVars.conf
    and comment out the piholeDNS1 and piholeDNS2 lines
    #piholeDNS1=...
    #piholeDNS2=...

    edit
    sudo nano /etc/dnsmasq.d/01-pihole.conf
    and comment out all lines starting with server=
    #server=...

    This makes sure DNSCrypt is always used and not reset to the DNS servers you provided in the initial setup.
    (Pi-hole will remove the server= lines on the next update if they are commented out, else they will silently reappear and DNSCrypt will be bypassed)


**Restart dnsmasq**

    sudo service dnsmasq restart


***


**Now you should be using encrypted DNS lookups!**

Check these sites to verify opertation:

Verify DNSSec if chosen provider is DNSSec enabled, [Test DNSSec](http://dnssec.vs.uni-due.de/)

Check DNS leaks, [DNS leak test](https://www.dnsleaktest.com/)

Run nslookup pi-hole.net to check your Pihole is using 127.0.0.1#53 as it's DNS. If not, check the IP config of your Pi (/etc/dhcpcd.conf if using static IP) and check that /etc/resolv.conf is using 127.0.0.1

***