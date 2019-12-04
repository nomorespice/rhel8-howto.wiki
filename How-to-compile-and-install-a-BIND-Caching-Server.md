BIND (Berkeley Internet Name Domain), or named is the most widely used Domain Name System (DNS) software on the Internet. It can be configured to perform a variety of DNS roles, the two most common are authoritative and recursive modes. This procedure will guide you through the source compilation and installation process on a Red Hat Enterprise Linux 8 server.

<div class="content-box-yellow">
This document assumes that:
- you installed the RHEL 8 x64 Operating System using <a href="https://blog.doit.state.nm.us/wordpress/how-to-install-rhel-8-from-kickstart">this guide</a>
- you are performing these tasks as root
- you are performing these tasks in order, as some tasks require others to be completed first
</div>

Install required software.

<div class="scroll-box"><pre>
yum -y install openssl-devel.x86_64
yum -y install python36.x86_64
</pre></div>

Download and compile the BIND software.

<div class="scroll-box"><pre>
mkdir /var/src
cd /var/src
wget https://downloads.isc.org/isc/bind9/9.11.13/bind-9.11.13.tar.gz
tar -zxvf bind-9.11.13.tar.gz
cd bind-9.11.13
./configure --sbindir=/usr/sbin
make
make install
</pre></div>

Create the named user and group.

<div class="scroll-box"><pre>
groupadd named
useradd -g named -M -d /var/named/chroot -s /sbin/nologin named
passwd -l named
</pre></div>

Build the base file and directory structure under /var/named/chroot.

<div class="scroll-box"><pre>
mkdir -p /var/named/chroot
mkdir /var/named/chroot/dev
mknod /var/named/chroot/dev/null c 1 3
mknod /var/named/chroot/dev/zero c 1 5
mknod /var/named/chroot/dev/random c 1 8
mknod /var/named/chroot/dev/urandom c 1 9
mkdir /var/named/chroot/etc
mkdir -p /var/named/chroot/var/log
mkdir /var/named/chroot/var/named
mkdir /var/named/chroot/var/run
cp -p /etc/localtime /var/named/chroot/etc/localtime
touch /var/named/chroot/var/run/named.pid
touch /var/named/chroot/var/run/named.stats
touch /var/named/chroot/var/run/named.db
</pre></div>

Setup the named logging infrastructure.

<div class="scroll-box"><pre>
touch /var/named/chroot/var/log/named-query.log
touch /var/named/chroot/var/log/named-security.log
touch /var/named/chroot/var/log/named-rate-limit.log
touch /var/log/named.log

/bin/cat <<\EOT >/etc/rsyslog.d/15-named.conf
if $programname == 'named' then /var/log/named.log
& stop
EOT

systemctl restart rsyslog

sed -i '/\/var\/log\/messages/ a \/var\/log\/named.log' /etc/logrotate.d/syslog
</pre></div>

Create the rndc (remote name daemon control) key file and associated links.

<div class="scroll-box"><pre>
rndc-confgen -a -A hmac-sha256 -c /var/named/chroot/etc/rndc.key -r /dev/urandom -u named
</pre></div>

Create the main named configuration file.

<div class="content-box-yellow">
Note for this named.conf configuration:
<ul>
<li>RFC 1918 bogon query access has been disabled (except 10.0.0.0/8- which is assumed to be "internal".</li>
<li>Only internal 10.0.0.0/8 IP addresses can sucessfully query this service.</li>
<li>The BIND named service runs "chrooted" in the /var/named/chroot/ directory so the default SELinux rules will apply.</li>
<li>IPv6 has been disabled.</li>
<li>RRL (Response Rate Limiting) has been enabled.</li>
<li>DNSSEC (Domain Name System Security Extensions) has been disabled.</li>
</ul>
</div>

<div class="scroll-box"><pre>
/bin/cat <<\EOT >/var/named/chroot/etc/named.conf
acl "bogon" {
 0.0.0.0/8;
 169.254.0.0/16;
 172.16.0.0/12;
 192.0.0.0/24;
 192.0.2.0/24;
 192.168.0.0/16;
 198.51.100.0/24;
 203.0.113.0/24;
 224.0.0.0/3;
};
acl "internal" {
 10.0.0.0/8;
 localhost;
};

include "/etc/rndc.key";
controls { inet 127.0.0.1 allow { 127.0.0.1; } keys { rndc-key; }; };

options {
 directory "/var/named";
 pid-file "/var/run/named.pid";
 statistics-file "/var/run/named.stats";
 dump-file "/var/run/named.db";
 zone-statistics yes;
 recursive-clients 4000;
 version none;
 allow-query { internal; };
 allow-recursion { internal; };
 minimal-responses yes;
 listen-on-v6 { none; };
 max-udp-size 1220;
 edns-udp-size 1220;
 interface-interval 0;
 blackhole { bogon; };
 allow-transfer {"none";};
 managed-keys-directory "/var/named";
 rate-limit { responses-per-second 40; ipv4-prefix-length 32; };
 dnssec-enable no;
 dnssec-validation no;
};

logging {
 channel default_syslog { syslog local2; severity info; };
 channel dns_security { file "/var/log/named-security.log" versions 3 size 10m; severity info; print-time yes; };
 category security { dns_security; };
 channel dns_queries { file "/var/log/named-query.log" versions 5 size 200m; severity dynamic; print-time yes; };
 category queries { dns_queries; };
 channel rate_limiting_log { file "/var/log/named-rate-limit.log" versions 3 size 50m; severity info; print-time yes; };
 category rate-limit { rate_limiting_log; default_debug; };
 channel junk { null; };
 category lame-servers { null; };
 category update { null; };
 category update-security { null; };
 category edns-disabled { null; };
};

zone "." in { type hint; file "/etc/named.root.hints"; };
EOT
</pre></div>

Build the root hints file.

<div class="scroll-box"><pre>
dig +bufsize=1200 +norec NS . @a.root-servers.net > /var/named/chroot/etc/named.root.hints
</pre></div>

Set the appropriate permissions and SELinux security context on all directories and files.

<div class="scroll-box"><pre>
chown -R root:named /var/named/chroot/.
find /var/named/chroot/. -type f -print | xargs chmod u=rw,og=r
find /var/named/chroot/. -type d -print | xargs chmod u=rwx,og=rx
chmod o= /var/named/chroot/etc/*.conf

chown root:root /var/named/chroot/var/
chmod u=rwx,og=x /var/named/chroot/var/
chown root:named /var/named/chroot/var/run/
chmod ug=rwx,o=rx /var/named/chroot/var/run/

chown root:named /var/named/chroot/var/log/
chmod ug=rwx,o=rx /var/named/chroot/var/log/
chmod ug=rwx,o=rx /var/named/chroot/var/log/*

chown -R named:named /var/named/chroot/var/named/
chmod -R ug=rwx,o=rx /var/named/chroot/var/named/

restorecon -Rv /var/named/chroot/
chcon -t var_run_t /var/named/chroot/var/run
</pre></div>

Build, enable and start the named systemd service.

<div class="scroll-box"><pre>
/bin/cat <<\EOT >/usr/lib/systemd/system/named.service
[Unit]
Description=Berkeley Internet Name Domain (DNS)
After=network.target

[Service]
Type=simple
PIDFile=/var/named/chroot/var/run/named.pid
ExecStartPre=/bin/bash -c '/usr/sbin/named-checkconf -t /var/named/chroot -z /etc/named.conf'
ExecStart=/usr/sbin/named -4 -t /var/named/chroot -u named -c /etc/named.conf
ExecReload=/bin/sh -c '/usr/sbin/rndc reload > /dev/null 2>&1 || /bin/kill -HUP $MAINPID'
ExecStop=/bin/sh -c '/usr/sbin/rndc stop > /dev/null 2>&1 || /bin/kill -TERM $MAINPID'
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOT

systemctl enable --now named
</pre></div>