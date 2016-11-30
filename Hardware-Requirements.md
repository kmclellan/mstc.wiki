# Hardware Requirements

The minimum requirements for this application is an old computer connected to a network with Wi-Fi.  You do not need internet access but if you do not have internet access then the application will only be available to users on site (for booking) and will not be able to send emails.

## For the server

An old computer with at least 2GB of RAM should be adequate.  I would recommend buying an inexpensive SSD (Solid State Drive) for it, perhaps 40GB in size.  If the computer comes with a hard disk drive (HDD) then this can be used for backups.

I would recommend installing the latest version of Debian (it is biased towards servers) or the latest version of Ubuntu with long term support (LTS)(can be difficult to upgrade to the next version though).  Any other flavour of linux will do if you have experience of it.

You can host the application on a server in a data centre but there are security issues involved with this as your clients' personal details could be obtained more easily if that server is hacked.  You will need to know what you are doing to ensure the security of the server.  Another disadvantage is that the application will only be available if you have access to the internet.  The monthly cost of external hosting is about the same as an internet connection.

The server should be located somewhere physically secure and cool/well ventilated.

## Internet Connection

If you decide to host the application yourself on site, and you want to connect the server to the internet then you should look for an ISP (internet service provider) that will provide you with a static IP.

## For the network

If you want to connect the application to the internet then you need a modem, DHCP server and firewall (frequently known as a router).  Many ISPs will provide you with one box that does all three plus Wi-Fi.  

If you do not want to connect the application to the internet then you will need a DHCP server (it gives devices on the local network addresses so that they can communicate with each other).  An old modem/router can be used for this.

You will want to connect a Wi-Fi access point to your network so users can connect to it wirelessly.  Again, an old modem/router can probably be used for this if they offer Wi-Fi.  You should only use a Wi-Fi device that uses modern encryption such as WPA2.

The core devices on your network should be physically connected together with ethernet cables rather than wirelessly.

## Tablets, phones or laptop for users

Users in the centre will, more often than not, connect to the application through a tablet or phone.  Therapists and clients could use their own phones or a tablet.  Oxygen therapy operators could use a dedicated laptop or tablet.

Managing client records would probably be done most easily with a laptop or computer.

## For sending and receiving SMS messages (future feature)

An old android phone that is permanently plugged into a charger.  An inexpensive SIM (unlimited texts can be had for £5 per month or 2p each on PAYG).

## Visitor Management (future feature)

Visitor logs for fire safety could be handled by the app in the future.  This could require an ethernet connected NFC reader and/or a dedicated tablet/old phone for signing into the building.