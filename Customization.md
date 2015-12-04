##How to customize Pi-Hole

You can customize Pi-Hole by specifying some of the options used in `gravity.sh`.

With you editor of choice, open `/etc/pihole/pihole.conf`.

The following configuration variables can be customized:

<table>
  <tbody>
      <tr>
         <th><code>piholeDir</code></th>
         <td>This is the base directory where the adlists are stored.</td>
      </tr>
      <tr>
         <th><code>adList</code></th>
         <td>This is the full location of the complete list used by dnsmasq to block ads.</td>
      </tr>
      <tr>
         <th><code>blacklist</code></th>
         <td>This is the full location of the blacklisted domains.</td>
      </tr>
      <tr>
         <th><code>whitelist</code></th>
         <td>This is the full location of the whitelisted domains.</td>
      </tr>
   </tbody>
</table>