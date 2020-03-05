# High level explanation

## Network Diagram

<img src="https://i.imgur.com/lwiRCmP.png" alt="Network Diagram" width="75%" height="75%">

### Key

**Black line:** Real connection

**Blue line:** Visualization of a connection

**Green line:** Network bridge

**Double line:** VPN Connection

**Single line:** Internet Connection

## Process of a connection

1. Client computer initiates connection to port 443 of the remote server.
2. 

# Softether VPN Server Setup

## Sources

[Softether's website](https://www.softether.org/)

[Digital ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-setup-a-multi-protocol-vpn-server-using-softether)

## Requirements:

**Local VPN Server:**
- CentOS 7 (or any RHEL OS)
- Two network interfaces on the LAN
- Connected to the internet

**Public VPN Server:**
- Fedora OS (or any RHEL OS)
- One network interface
- Connected to the internet
- Public IP address (port 443)

**Management Workstation:**
- Windows
- Connected to LAN and internet

## Setup of the local and remote VPN servers

### Commands

These commands should be the same for both Fedora and CentOS7.

```
yum install -y gcc binutils tar gzip chkconfig libc zlib openssl readline ncurses pthread
yum upgrade
firewall-cmd --add-port=443/tcp --permanent
firewall-cmd --add-port=5555/tcp --permanent
firewall-cmd --add-port=8888/tcp --permanent
wget https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.32-9731-beta/softether-vpnserver-v4.32-9731-beta-2020.01.01-linux-x64-64bit.tar.gz
tar xzvf softether-vpnserver-v4.32-9731-beta-2020.01.01-linux-x64-64bit.tar.gz
rm softether-vpnserver-v4.32-9731-beta-2020.01.01-linux-x64-64bit.tar.gz
cd vpnserver/
make
cd ..
mv vpnserver /usr/local
cd /usr/local/vpnserver/
chmod 600 *
chmod 700 vpnserver
chmod 700 vpncmd
vim /etc/init.d/vpnserver
```
Enter the following into the /etc/init.d/vpnserver file:
```bash
#!/bin/sh
# chkconfig: 2345 99 01
# description: SoftEther VPN Server
DAEMON=/usr/local/vpnserver/vpnserver
LOCK=/var/lock/subsys/vpnserver
test -x $DAEMON || exit 0
case "$1" in
start)
$DAEMON start
touch $LOCK
;;
stop)
$DAEMON stop
rm $LOCK
;;
restart)
$DAEMON stop
sleep 3
$DAEMON start
;;
*)
echo "Usage: $0 {start|stop|restart}"
exit 1
esac
exit 0
```
```
mkdir /var/lock/subsys
chmod 755 /etc/init.d/vpnserver
/etc/init.d/vpnserver start
chkconfig --add vpnserver 
cd /usr/local/vpnserver
./vpncmd
```

Select option 3, and run `check`. If everything comes back okay, you should be able to move forward. Exit out of vpncmd and run it another time, this time selecting option 1 for managing the server.

Leave all the options blank and ensure that you can connect to the server. If you get an error, ensure you have internet connection, that your firewall is set up correctly, and that the vpnserver process is running.

## Managing and configuring the servers

While it's possible to manage the servers entirely with the vpncmd utility, it's very difficult to do effectively and the documentation online isn't as supportive of it. In order to manage our VPN servers, we'll be using the [Softether server manager for Windows](https://www.softether-download.com/en.aspx?product=softether). 

Download and install the tool onto your windows workstation on the LAN. You only need the management tools, not the actual server. 

## Configuring the Remote Server

*Make sure that your remote server's port 443 is open to the public. The remote server's router should forward port 443 to the remote server.*

*Stateful Packet Inspection or "Dirty" packet inspection can block the VPN's packets, so it's recommended to disable/alter it for this setup.*

### Create a new connection setting in the Softether Server Manager
<img src="https://i.imgur.com/92LgkrE.png" alt="Step 1" width="50%" height="50%">

<img src="https://i.imgur.com/cDNlWpZ.png" alt="Step 2" width="75%" height="75%">

*The bit that's grayed out that says 242END won't be there during your initial config if you haven't set up a virtual hub yet.*

Replace the IP address in the photo with your own IP address, and yes, the password should be blank. You will be asked to set up a password when you log in for the first time. You'll need to create two different connection settings to manage the two different servers. 

### Configuring the remote server

1. Delete the Virtual Hub named "DEFAULT" if there is one listed.
2. Click "Create a Virtual Hub"
    1. Give it a name like "440END"
    2. Set an admin password
    3. Click "OK"
3. Click on the Virtual Hub name and click "Manage Virtual Hub"
    1. Click "Manage Users"
        1. Add a user "vpnuser"
        2. Add a user for each person you want to use the VPN
    2. Click "Virtual NAT and Virtual DHCP Server (SecureNAT)
        1. Ensure it's disabled
        2. Click "Disable SecureNAT" if it's enabled.

### Configuring the local server

1. Delete the Virtual Hub named "DEFAULT" if there is one listed.
2. Click "Create a Virtual Hub"
    1. Give it a name like "440ORG"
    2. Set an admin password
    3. Click "OK"
3. Click on the Virtual Hub name and click "Manage Virtual Hub"
    1. Click "Virtual NAT and Virtual DHCP Server (SecureNAT)"
        1. Ensure it's disabled
        2. Click "Disable SecureNAT" if it's enabled.
    2. Click "Manage Cascade Connections"
        1. Click "New"
        2. Name it something like "ORG->END"
        3. Enter the IP address of your remote server
        4. Select the virtual hub you created on the remote server. If it doesn't appear in the drop down list, go back and ensure that all of your settings on the remote VPN are correct.
        5. Enter the username and password for the user "vpnuser" you created.
        6. Click "OK"
        7. Click "Online"
4. Click "Local Bridge Setting"
    1. Select the name of your virtual hub
    2. Select "Bridge with Physical Existing Network Adapter
    3. Select one of your network adapters

# Connecting to the VPN

## Softether client

To begin, [download the Softether client for Windows](https://www.softether-download.com/en.aspx?product=softether).

First, create the setting. Add your IP address and select the virtual hub you created. Then enter the username and password you created when configuring the remote virtual hub.

<img src="https://i.imgur.com/9o2iGVu.png" alt="Step 1">

<img src="https://i.imgur.com/gpwiJWc.png" alt="Step 2">

To connect your computer to the VPN, simply double-click the connection you just created. If you don't have a DHCP server running on the remote server, you can wait for it to time out and then assign yourself an IP address.






