<h1 align="center">HurricaneNS</h1>
<p align="center">
  <strong>Easy-to-use xray TUI manager </strong><i>(panel)</i><br>
  Advanced traffic routing, subscriptions <i>(user management; v2ray-compatible)</i>, 
</p>

# Features
- **Easy to manage traffic routing with very detailed settings**: *route each domain/IP (or override/set DNS) trough specific outbound or even block; also includes features like `relay node`*
- **Subscription build-in server/user management**: *v2ray compatible subscription format, control how much traffic user can use, expiration of subscription, and overall basic features like `announce:` (for in-app subscription description) and support links; features like `Groups` let you manage many users at once (set settings, like quota, announce and other subscription based things*
- **Nodes system**: *manage for each xray node, control which connection for that specific node will be used or manage connections (per-node type, simplified version of `Connections` tab)*
- **Connections**: *manage each connection, create unique configurations for every need*
- **DoS Protection**: *make sure that users dont lag the servers, ban their subscription or restrict internet access (trough tunnel; named as `whitelist`, same as user goes over the set quota)*
- **Support CLI**: *recommended only for automated management, like website purchase would create user and give out ready-to-use subscription only after 1m (depends on configuration heavily, usually takes about 1-2m to do cold-apply with 10 nodes & 100+ domains in traffic rules)*
- **Basic xray features**: *encrypted connections, SNI/Outbounds (outbounds support exit proxy/s: SOCKS5, VLESS, Trojan, HTTP, SS) management, global quota, random ports (for non-stealth connections), subscription server manage (`/generate_204` support for if-server alive bot, gzip compression, rate-limiting/anti-crawlers protection), live connections log (use ONLY for debugging, shows every user traffic logs in real-time like domains that is connected to, by what configuration; shows announce and resets every UUID for temporary one to protect user when on), Splice (VLESS only; not recommended to use due making other components like XHTTP incompatible), whitelists (mainly if user had gone over the set quota; allow only set domains to be accessed), UUID auto-rotation (not recommended for a public service)*

---------

# Setup
```
curl -fsSL https://github.com/yzyworks-com-acc1/HurricaneNS/ | sudo bash
```
Setups subscription server & xray-conf panel

**Requires root-level access (or sudo; for systemctl sub-server)**

**Recommended to use with Arch/Ubuntu, requires `systemd` OS**

Run `xray-conf` to use the panel

----------

# Q&A _(short)_

> ### What is stealth connections?
> Per-node, 1 connection that has a set SNI/exit outbound configuration with specified port
>
> Usually port is 443 to make traffic look like a basic HTTPs connection to some website (depends on SNI)
>
> Ports are in format: {WAN port (outside port}:{LAN port (internal, router-to-server port)}; just enter port if WAN & LAN ports are the same

> ### What is N2N?
> **N2N: Node To Node**
> 
> **Required for nodes to forward traffic, basically how each node talks between each other**

> ### What is payload cap for? (sub server)
> To manage how much each subscription weights max, only use if users in Russia experience problems with fetching subscription/curl doesn't finish (has been proven that Russia's TSPU have a strange 16KB cap for some IPs exclusively, probably is per-provider thing)
