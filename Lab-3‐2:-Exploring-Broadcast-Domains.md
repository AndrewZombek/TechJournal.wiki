## Summary 
We start by capturing us pinging google. When inspecting it, the reply says it comes from what we know is the default gateway MAC address, which shows the ping reply went through the gateway. Then we specifically ping one person and see what happens from our end of the ping. We see the source being us and the destination being the MAC address of whoever we ping. Then we go and ping each other while capturing on Wireshark. Then we are able to look at it and see what happens when we get pinged. We are able to figure out that because we are on the same network that we don't use a default gateway to send pings.
## Commands:
+ ping 8.8.8.8 (Google)
+ ping 192.168.1.113 
+ ping 192.168.1.114 
+ ipconfig /all (to see the default gateway IP address) 
+ ping 192.168.1.250 (default gateway IP address)
## Tips:
ipconfig /all command is super useful to find IP addresses, like i used in this lab to find and ping the default gateway to see if it was the same as google ping reply source. 