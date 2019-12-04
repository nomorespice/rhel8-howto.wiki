## How to install RHEL 8 from kickstart

Red Hat Enterprise Linux 8 provides core operating system functions and capabilities for application infrastructure. This guide will walk you through the process of installing and securing a Red Hat Enterprise Linux 8 server.

> This document assumes that:
> - you are installing the RHEL 8 x64 Operating System
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Automate your server install utilizing the following kickstart file

> **Be sure to modify the following to customize for your environment:**
> - Modify the HTTP install IP/URL address
> - Add an encrypted root password
> - Modify the initial username and encrypted password
> - Set the appropriate partition sizes for the disk mounts
> - Add any required initial RPM packages
> - Modify the domain resolultion information

```bash
%pre
iotty=`tty`
exec < $iotty > $iotty 2> $iotty

echo -n "Enter hostname: "
read NAME
sleep 1
echo "network --hostname=$NAME" >> /tmp/networkhost.txt
%end

install
text
url --url=http://192.168.1.10/rhel8
lang en_US.UTF-8
keyboard --vckeymap=us --xlayouts='us'
network --device=eth0 --onboot=on --activate
%include /tmp/networkhost.txt
rootpw --iscrypted SECRET
firewall --service=ssh
firstboot --disabled
authconfig --enableshadow --passalgo=sha512
user --name=USERNAME --gecos="USER NAME" --uid=1010 --gid=1010 --groups=wheel --password="SECRET" --iscrypted
selinux --enforcing
timezone America/Denver --isUtc --nontp
ignoredisk --only-use=sda
bootloader --location=mbr --boot-drive=sda --append="net.ifnames=0 biosdevname=0 modprobe.blacklist=floppy audit=1 audit_backlog_limit=8192"
clearpart --none --initlabel
part swap --fstype="swap" --ondisk=sda --size=2000
part /boot --fstype="xfs" --ondisk=sda --size=500
part /tmp --fstype="xfs" --ondisk=sda --size=2000 --fsoptions="nodev,noexec,nosuid"
part /home --fstype="xfs" --ondisk=sda --size=5000 --fsoptions="nodev"
part /var --fstype="xfs" --ondisk=sda --size=10000 --fsoptions="nodev"
part /var/tmp --fstype="xfs" --ondisk=sda --size=2000 --fsoptions="nodev,noexec,nosuid"
part /var/log --fstype="xfs" --ondisk=sda --size=5000 --fsoptions="nodev,noexec,nosuid"
part /var/log/audit --fstype="xfs" --ondisk=sda --size=5000 --fsoptions="nodev,noexec,nosuid"
part / --fstype="xfs" --ondisk=sda --grow --size=200
repo --name="BaseOS" --baseurl=http://192.168.1.10/mirror/rhel_8_x86_64/BaseOS
repo --name="appstream" --baseurl=http://192.168.1.10/mirror/rhel_8_x86_64/AppStream
syspurpose --role="RHEL Server" --sla="Standard" --usage="Production"
%packages --ignoremissing
@core
-iwl1000-firmware
-iwl100-firmware
-iwl105-firmware
-iwl135-firmware
-iwl2000-firmware
-iwl2030-firmware
-iwl3160-firmware
-iwl3945-firmware
-iwl4965-firmware
-iwl5000-firmware
-iwl5150-firmware
-iwl6000-firmware
-iwl6000g2a-firmware
-iwl6050-firmware
-iwl7260-firmware
at
bind-utils
chrony
gcc
insights-client
lsof
mailx
make
mlocate
net-tools
net-snmp
net-snmp-utils
policycoreutils-python
policycoreutils-python-utils
postfix
qperf
setools
vim-enhanced
wget
zlib-devel
%end

%post --log=/root/ks-post.log

## Network

/bin/touch /etc/NetworkManager/conf.d/10-globally-managed-devices.conf

/bin/rm -f /etc/sysconfig/network-scripts/ifcfg-ens*
/bin/rm -f /etc/sysconfig/network-scripts/ifcfg-eno*

/bin/cat << EOT >/etc/resolv.conf
domain DOMAIN NAME
options ndots:2
search DOMAIN NAME
nameserver 192.168.1.2
EOT

%end

reboot
```
### Configure the Chrony time service

> Be sure to add your own NTP server IP address/host name.

```bash
/bin/sed -i '1,3d' /etc/chrony.conf
/bin/sed -i '1s/^/server 192.168.1.2 iburst \n/' /etc/chrony.conf
EOT
```

## Configure the SNMP service

> Be sure to modify the following to customize for your environment:
> - Modify syslocation
> - Add a valid syscontact
> - Add appropriate disk mounts to monitor
> - Modify the SNMP username
> - Modify the SHA and AES keys

```bash
/bin/mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.orig
/bin/cat << EOT >/etc/snmp/snmpd.conf
view all    included  .1                               80
syslocation SOME LOCATION
syscontact contact@example.com
disk / 10000
disk /boot 10000
disk /var 10000
disk /tmp 10000
disk /home 10000
disk /var/log 10000
disk /var/log/audit 10000
disk /var/tmp 10000
dontLogTCPWrappersConnects yes
rouser USERNAME
EOT

/bin/echo -E 'createUser USERNAME SHA "SHA-KEY" AES AES-KEY' >> /var/lib/net-snmp/snmpd.conf
/bin/systemctl enable snmpd
```

### Configure the postfix mail service.

> Be sure to modify the following to customize for your environment:
> - Modify the relay host (if one exists)
> - Add a valid email address to forward mail that is destined for the local root account

```bash
/bin/sed -i "/an.ip.add.ress/ a relayhost = [RELAY.EXAMPLE.COM]" /etc/postfix/main.cf
/bin/sed -i "s/#header_checks/header_checks/g" /etc/postfix/main.cf
/bin/echo -E "disable_vrfy_command = yes" >> /etc/postfix/main.cf
/bin/echo -E "recipient_canonical_maps = hash:/etc/postfix/recipient_canonical" >> /etc/postfix/main.cf
/bin/echo -E "root ADMIN@EXAMPLE.COM >> /etc/postfix/recipient_canonical
/sbin/postmap hash:/etc/postfix/recipient_canonical
/bin/systemctl enable postfix
```

### Configure the rsyslog service

```bash
/bin/sed -i "/#### RULES ####/ i # Disable rate-limiting" /etc/rsyslog.conf
/bin/sed -i '/#### RULES ####/ i \$SystemLogRateLimitInterval 0' /etc/rsyslog.conf
/bin/sed -i '/#### RULES ####/ i \$SystemLogRateLimitBurst 0' /etc/rsyslog.conf
/bin/sed -i '/#### RULES ####/ i \$RepeatedMsgReduction off' /etc/rsyslog.conf
/bin/sed -i '/#### RULES ####/ i #' /etc/rsyslog.conf
```

### Configure the journald service

```bash
/bin/sed -i 's/#ForwardToSyslog=no/ForwardToSyslog=yes/' /etc/systemd/journald.conf
/bin/sed -i 's/#Compress=yes/Compress=yes/' /etc/systemd/journald.conf
/bin/sed -i 's/#Storage=auto/Storage=persistent/' /etc/systemd/journald.conf
```

### Configure cron/at command access

```bash
/bin/echo "root" > /etc/cron.allow
/bin/echo "root" > /etc/at.allow
```
