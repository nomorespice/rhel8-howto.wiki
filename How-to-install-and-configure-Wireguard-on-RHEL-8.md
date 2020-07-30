WireGuard is a free and open-source software application and communication protocol that implements virtual private network (VPN) techniques to create secure point-to-point connections in routed or bridged configurations. This procedure will guide you through the installation and configuration on a Red Hat Enterprise Linux 8 server.

> This document assumes that:
> - you installed the RHEL 8 x64 Operating System according to [How to install RHEL 8 via kickstart](https://github.com/nomorespice/rhel8-howto/wiki/How-to-install-RHEL-8-via-kickstart)
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install required software

```bash
dnf --enablerepo=epel install kmod-wireguard wireguard-tools
```

### Configure DNSCrypt Proxy service

> Disable the socket requirement for the service

### Optional - Configure named (BIND) to forward requests to the DNSCrypt Proxy service

> Add the following forward statements to the global options in named.conf

```bash
  forwarders { 127.0.0.1 port 8053; };
  forward only;
```

```bash
/bin/sed -i "s/Requires=dnscrypt-proxy.socket/#Requires=dnscrypt-proxy.socket/" /usr/lib/systemd/system/dnscrypt-proxy.service
/bin/sed -i "s/Also=dnscrypt-proxy.socket/#Also=dnscrypt-proxy.socket/" /usr/lib/systemd/system/dnscrypt-proxy.service
```
> Setup the service to listen on port 8053

```bash
/bin/sed -i "/listen_addresses/ a listen_addresses = ['127.0.0.1:8053', '[::1]:8053']" /etc/dnscrypt-proxy/dnscrypt-proxy.toml
```

> Enable and start the DNSCrypt service

```bash
systemctl enable dnscrypt-proxy --now
```