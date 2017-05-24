* [Compatibility with VPN servers using legacy IPsec ciphers](#compatibility-with-vpn-servers-using-legacy-ipsec-ciphers)
* Orphaned pppd processes
* DNS resolution issues
   + .local domain
   + [NetworkManager ≤ 1.6.2 and Systemd-resolved ignoring VPN server's DNS](#networkmanager--162-and-systemd-resolved-ignoring-vpn-servers-dns)

## Compatibility with VPN servers using legacy IPsec ciphers

NetworkManager-l2tp as of version 1.2.6 (and 1.0.6 in the 1.0.x series) uses the default Libreswan or strongSwan ciphers for the initial proposal.

See the user specified IPsec cipher suites section in the README.md file for an example of how to supplement the Libreswan or strongSwan default ciphers with your own :

    https://github.com/nm-l2tp/network-manager-l2tp#user-specified-ipsec-ikev1-cipher-suites


### NetworkManager ≤ 1.6.2 and Systemd-resolved ignoring VPN server's DNS

NetworkManager 1.6 introduced support for the systemd-resolved local DNS forwarder backend.

Some Linux distributions have switched from DNSMasq to Systemd-resolved for DNS. Unfortunately with NetworkManager ≤ 1.6.2 because the _ppp_ interfaces isn't _"managed"_ by NetworkManager the VPN server's DNS configuration was being ignored as described in [bug# 779087 on bugzilla.gnome.org](https://bugzilla.gnome.org/show_bug.cgi?id=779087).

A workaround is to rollback to using DNSMasq:

1. Edit `/etc/NetworkManager/NetworkManager.conf` and add the following line under the `[main]` section:
```
dns=dnsmasq
```

2. Backup the Systemd `resolv.conf` file (NetworkManager should create a new one):
```
sudo mv /etc/resolv.conf /etc/resolv.conf.systemd
```

3. Disable and stop the systemd-resolved service:
```
sudo systemctl disable systemd-resolved
sudo systemctl stop systemd-resolved
```

4. Restart network-manager
```
sudo systemctl restart NetworkManager
```


