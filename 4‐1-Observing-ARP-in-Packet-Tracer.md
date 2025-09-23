In Packet Tracer, we start by creating 4 pcs and 1 switch. Then we gather the following info from the first PC, 
What is the MAC address of the ethernet adapter on PC0?:
0090.2157.0653. 
Is there an IP address?:
No. 
Are there IP addresses assigned?:
Not yet. 
Then we go into the command prompt of the first PC and do the arp -a command. Following we give the PC's all their own IP addresses. We look into the switch for its MAC address table and we see there is nothing. Then we hook up wires from PCs to switch. Then we ping all PCs from each PC. Then we relook at the MAC address table and copy down the info. 
## Used commands 
arp -a  
  
ping_____
## Problems
Not connecting switches correctly. 
