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

## Commands: 
arp -a     ping_____
