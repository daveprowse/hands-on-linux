# HLNS Webinar &mdash; September 22-23, 2026

## Day 1 &mdash; 9-22-2026
Great session everyone! :thumbsup: Sorry I couldn't get to Docker Networking!  Can't wait for tomorrow! :computer: :fire: 
Let's wrap up some loose ends...

> Note: The lab docs are [here](<https://github.com/daveprowse/hands-on-linux>). Please star it if you like it!

- Two people asked about Grafana. It just so happens that the Grafana team has a webinar tomorrow: ***Intro to Kubernetes monitoring in Grafana Cloud*** directly after our webinar finishes at 2pm ET.  **[Link](<https://grafana.com/go/webinar/kubernetes-monitoring-with-grafana-cloud>)**. The stars are aligning!

- I might have misspoke when someone asked about metadata and `rsync`. It was indeed `-a` that allows the copying of metadata - such as permissions, ownership, etc... I mentioned this during the lab, but then I think I started mumbling something about `-t`. That only preserves the modification times for metadata - handy, but not the initial flag you need, which again, like we used in the lab, is `-a` which includes `t` flag, plus the flags p, g, o, l, and D.  
See `man rsync` for more.

- I was fumbling around for the man pages for rsyslog (which I obviously never use). They are
  - man rsyslogd
  - man rsyslog.conf
Silly me! Sorry about that.

- There was a question about `rsyslog` with TLS. I did mention that you need `rsyslog-gnutls`. However, I did not mention that you need `ca-certificates` as well. This would be a super-cool video to do. It's on my list for YouTube.  It typically uses port 6514.

- There was an excellent question about SSH and systemd working together on port 22 at the same time. I might not have answered that accurately. I don't remember, but it's a cool topic so here's some more information. First of all, there are two methods for this: ssh.service and ssh.socket. The socket method could be considered to be the "modern" way. However, CentOS 10, Debian 13, and some others still work with the ssh(d) service way and not the socket. 
  - **As a service**: the ssh service (or sshd on CentOS) runs normally (as we ran it in the lab). It is active and enabled. It runs all the time and systemd is not involved (at least directly with the service). 
  - **As a socket**: In this case, ssh.socket (or sshd.socket in CentOS) runs. This would have to be enabled. So you would do `sudo systemctl --now enable ssh.socket`. Then, you would stop the ssh service `sudo systemctl stop ssh.service`. In this method, the socket (which is controlled by systemd) *triggers* the service. So the service only runs when an SSH connection is made. You will see this if you do a `systemctl status ssh.service` - it will show as a service hat is triggered by ssh.socket. This is designed to save on memory used by the service. Pretty slick, but I have yet to see it become mainstream in Linux distros. But I'll be sure to keep an eye on it...

> For those of you that are new to Linux, you might also like my latest video: 
> https://www.youtube.com/watch?v=1KEkceIvgh8

**See you all tomorrow!** :wave: 

---

---------------------
## HLNS Webinar 9-23-2026 Day 2
Great session once again! 
MS shared a great [link](<https://downloads.cisecurity.org/#/>). Lots of awesome Linux benchmarks there. 

Here's some of the stuff that was requested:

### SSH Tunneling (See image)

![SSH-Tunneling](../images/ssh-tunneling.png)

IMPORTANT! This is normally not secure. It can be done in a “relatively” secure way by using a “jump server” (hardened SSH box)

Basic example is using email 
Example 1 creates a tunnel and allows the connectivity of data (email) from the client to the server on a specific port: 32587.
The email client needs to be configured to use localhost:32587 in order to connect to the email server. 
That is then forwarded by the SSH server to port 587.

-L is used for local port forwarding
-R is used for reverse forwarding

Notes:
To make tunneling work on an SSH server you might have to do the following:
Enable GatewayPorts
Enable AllowTcpForwarding
Conversely, these (and other nearby settings) should be disabled for more security!

### Custom `firewalld` zone and policy (for blocking ingress and egress)
1. Create a new zone file in `/etc/firewalld/zones/ssh-strict.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<zone>
  <short>SSH Strict</short>
  <description>Drops all inbound traffic except for SSH on port 22.</description>
  <target>DROP</target>
  <service name="ssh"/>
</zone>
```
or something similar
2. Create an outbound policy file: `/etc/firewalld/policies/ssh-outbound-strict.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<policy target="DROP">
  <short>SSH Outbound Strict</short>
  <description>Drops all outbound traffic from the ssh-strict zone except SSH on port 22.</description>
  <ingress-zone name="ssh-strict"/>
  <egress-zone name="HOST"/>
  <rule family="ipv4">
    <port port="22" protocol="tcp"/>
    <accept/>
  </rule>
</policy>
```
or something similar
3. Reload the firewall
```console
sudo firewall-cmd --reload
```
---
Or, you could run individual commands. A couple examples:
```console
# 1. Create the permanent custom zone
sudo firewall-cmd --permanent --new-zone=ssh-strict
sudo firewall-cmd --permanent --zone=ssh-strict --set-target=DROP
sudo firewall-cmd --permanent --zone=ssh-strict --add-service=ssh

# 2. Create the policy to block outbound traffic
sudo firewall-cmd --permanent --new-policy=ssh-outbound-strict
sudo firewall-cmd --permanent --policy=ssh-outbound-strict --set-target=DROP
sudo firewall-cmd --permanent --policy=ssh-outbound-strict --add-ingress-zone=ssh-strict
sudo firewall-cmd --permanent --policy=ssh-outbound-strict --add-egress-zone=HOST

# 3. Allow only outbound port 22 inside that policy
sudo firewall-cmd --permanent --policy=ssh-outbound-strict --add-rich-rule='rule family="ipv4" port port="22" protocol="tcp" accept'

# 4. Reload to apply
sudo firewall-cmd --reload
```
---
**It goes on and on!**

---------------------
Someone else asked about targets and mounts. Brief description to follow and link to video:
### Targets
synchronization points or "grouping mechanisms" (files ending in .target). They do not run processes themselves; instead, they group other units (services, mounts, other targets) together
### Mounts
Mounts are units (files ending in .mount) that manage filesystems. They translate traditional /etc/fstab entries into native systemd units at runtime.
> Note: When systemd activates services (often triggered by a target), it places those processes into specific cgroup slices. You can configure resource limits directly inside a .service or .mount file (e.g., MemoryMax=2G), and systemd will write those constraints straight to the cgroup hierarchy
I don't see any upcoming systemD webinars. There's only a handful of people on the planet that can actually teach it. Sander is one, but I don't see one. The closest is the Linux Internals webinar coming up in October: [link](<https://www.oreilly.com/live-events/linux-internals-ins-and-outs-updated/0642572442842/>).

## That's all for now, great session everyone! Take care!

-----------------------
