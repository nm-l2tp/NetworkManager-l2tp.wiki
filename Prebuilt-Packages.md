The following lists some official and 3rd party repositories with a NetworkManager-l2tp package, it also provides instructions (or links to instructions) on how to install.

* [Fedora](#fedora)
* [RHEL 7 and CentOS 7](#red-hat-enterprise-linux-7-and-centos-7)
* [Ubuntu](#ubuntu)
* [Debian](#debian)
* [Arch Linux](#arch-linux)
* [openSUSE and SUSE Linux Enterprise Server](#opensuse-and-suse-linux-enterprise-server)

## Fedora
Issue the following to install NetworkManager-l2tp and its GNOME companion package :

    sudo dnf install NetworkManager-l2tp NetworkManager-l2tp-gnome

If you wish to switch from libreswan to strongswan for the IPsec support with this VPN plugin, first uninstall libreswan then install strongswan:

    sudo rpm -e libreswan
    sudo dnf install strongswan

## Red Hat Enterprise Linux 7 and CentOS 7

Install the [EPEL](https://fedoraproject.org/wiki/EPEL) repository which on CentOS can be done by running the following:

    sudo yum install epel-release

or on Red Hat Enterprise Linux 7 by running the following :

    wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    sudo rpm -Uvh epel-release-latest-7*.rpm

Issue the following to install NetworkManager-l2tp and its GNOME companion package :

    sudo yum install NetworkManager-l2tp NetworkManager-l2tp-gnome

## Ubuntu
#### Ubuntu 17.10 and later
Issue the following to install network-manager-l2tp and its GNOME companion package :

    sudo apt install network-manager-l2tp network-manager-l2tp-gnome

If you wish to switch from strongswan to libreswan for the IPsec support, issue:

    sudo apt install libreswan

#### Ubuntu 14.04, 16.04 and 17.04
Add the PPA from :
* https://launchpad.net/~nm-l2tp/+archive/ubuntu/network-manager-l2tp

by running:

    sudo add-apt-repository ppa:nm-l2tp/network-manager-l2tp
    sudo apt update

Issue the following to install network-manager-l2tp and its GNOME companion package :

    sudo apt install network-manager-l2tp network-manager-l2tp-gnome

With Ubuntu 16.04 and later, if you wish to switch from strongswan to libreswan for the IPsec support, issue:

    sudo apt install libreswan

## Debian
#### Debian Sid
Issue the following to install network-manager-l2tp and its GNOME companion package :

    sudo apt install network-manager-l2tp network-manager-l2tp-gnome

If you wish to switch from strongswan to libreswan for the IPsec support, issue:

    sudo apt install libreswan

## Arch Linux

networkmanager-l2tp package can be found in [Arch User Repository (AUR)](https://wiki.archlinux.org/index.php/Arch_User_Repository) :
* https://aur.archlinux.org/packages/networkmanager-l2tp

## openSUSE and SUSE Linux Enterprise Server

#### openSUSE Tumbleweed

Issue the following to install NetworkManager-l2tp and its GNOME companion package :

    sudo zypper install NetworkManager-l2tp NetworkManager-l2tp-gnome

#### openSUSE Leap 14.3 and 14.3, openSUSE 13.2 and SLE 12

Instructions for installing NetworkManager-l2tp-gnome package can be found on the following page :

* https://software.opensuse.org/download.html?project=home%3Adkosovic&package=NetworkManager-l2tp-gnome

**Note:** NetworkManager-l2tp 1.0.8 is the latest version for NetworkManager 0.9.8 or 1.0 based Linux distributions.