Go into Command center. Open wire shark to record. Use the Command arp - a and look at wire shark to see what it does. Find where it gives a response and see what it says. Ping one of your neighbors computers and see what happens. Broadcasts a message to everyone to get the specific address to respond and have an answer. 
## How ARP works: 
Let’s say PC1 (192.168.1.10) wants to send data to PC2 (192.168.1.20) on the same network:

Check ARP Table:

PC1 checks its ARP cache (local table) to see if it already knows the MAC address for 192.168.1.20.

If Not Found → Send ARP Request:

PC1 sends an ARP Request as a broadcast:

"Who has 192.168.1.20? Tell 192.168.1.10."

ARP Reply:

PC2 responds with an ARP Reply (unicast):

"192.168.1.20 is at AA:BB:CC:DD:EE:FF."

Update ARP Table:

PC1 saves the IP-to-MAC mapping in its ARP table for future use.

Now it can send packets directly to that MAC address.
## OSI Model
<html>
<body>
<!--StartFragment--><html><head></head><body>
Layer | Name | Function (Simple Explanation)
-- | -- | --
7 | Application | Where the user interacts with the network (e.g. web browsers, email).
6 | Presentation | Translates data so apps can understand it (e.g. encryption, file formats like JPEG or MP4).
5 | Session | Manages sessions or conversations (starts, keeps, ends a connection).
4 | Transport | Ensures reliable delivery of data (e.g. TCP/UDP). Breaks data into segments.
3 | Network | Determines the best path to send data. Uses IP addresses (e.g. routers, IP).
2 | Data Link | Moves data between devices on the same network. Uses MAC addresses.
1 | Physical | The actual hardware — cables, switches, electrical signals, etc.

</body></html><!--EndFragment-->
</body>
</html>

## Commands: 
arp -a     ping_____
