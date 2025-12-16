### IP-CHECK
This is used by the VPN Check LXC to check the VPN status of the router.  This checks to see what the current Starlink IP is.

The Code running on the VPN-LXC calls this script to get the Starlink IP, then the script will determine if the VPN is connected and capture the data for the MySQL database and generate a notification if needed.

The Dockerfile builds PHP-Apache container and will copy in two PHP files.  One is a generic index page and the other will return the current IP.