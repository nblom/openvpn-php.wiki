
[Previous step - installing virtualbox](install-virtualbox.md)

Installation
------------
When you boot FreeBSD from the CD, select the following:

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd00.png?raw=true =450x)

Choose a keyboard that suits you.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd01.png?raw=true =450x)

Choose a hostname that you will point to the DNS. **Do not forget to point hosname against external IP in dnsen**, do it now, just to be sure.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd02.png?raw=true =450x)

Uncheck (using the spacebar) games, lib32 and ports.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd03.png?raw=true =450x)

Select Auto (UFS)

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd04.png?raw=true =450x)

Select Entire Disk

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd05.png?raw=true =450x)

Select GPT

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd06.png?raw=true =450x)

Select Finish

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd07.png?raw=true =450x)

Select Commit

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd08.png?raw=true =450x)

Wait for the installation is finished.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd09.png?raw=true =450x)

Set a root password.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd10.png?raw=true =450x)

Select the built-in network interface. And take note of the interface name (if not em0, later changes are required)

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd11.png?raw=true =450x)

Select Yes, you want IPv4

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd12.png?raw=true =450x)

Select No, you do not want DHCP.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd13.png?raw=true =450x)

Enter the IP manually.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd14.png?raw=true =450x)

Say you *dont* want IPv6 (requires its own / 64)

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd15.png?raw=true =450x)

Add two name servers.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd16.png?raw=true =450x)

Select Yes.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd17.png?raw=true =450x)

Select appropriate region.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd18.png?raw=true =450x)

Select appropriate country.

Select Yes.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd20.png?raw=true =450x)

Deselect dumdev (you deselect with spaces).

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd21.png?raw=true =450x)

Select **Yes**, you want to add a user (to be able to log on using ssh)

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd22.png?raw=true =450x)

Fill in the details, remember to add the new user to the group **wheel**.
Use same password to root.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd23.png?raw=true =450x)
![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd24.png?raw=true =450x)

Choose exit.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd25.png?raw=true =450x)

Choose No.

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd26.png?raw=true =450x)

Eject the virtual CD and select reboot.

![Virtualbox screenshot](https://github.com/nblom/openvpn-php/raw/master/images/virtualbox20a.png?raw=true)

![FreeBSD install step](https://github.com/nblom/openvpn-php/raw/master/images/freebsd27.png?raw=true =450x)

Wait for booting to be complete.

[Next step - configurating freebsd](install.md)


