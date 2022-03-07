_**3/06/2 Entry 8 Tech-Journal**_
***

**Lab 7-1: NAT in Packet Tracer**
<br>
<br>
1 If I am being entirely honest, I don't really know what happened in this lab, I got so lost in all of the router commands I don't really know what the result was. I know that 
<br>
<br>
2 To put a router into the correct mode in the cli tab, I needed to use the commands **'enable'** and then **'config t'** I also used the commands **'ip Nat outside'** and **'ip nat inside'** as well as **'interface FastEthernet0/0'** in order to specify what port to use the ip Nat commands. 
<br>
<br>
**'ip nat pool champ 216.93.144.50 216.93.144.50 netmask 255.255.255.0'** "Next, create an Address Pool called "champ" for the Public IP addresses that 192.168.3.0 clients can use." the ip is put twice because it is a range, beginning and end, but it begins and ends on the same ip. 
<br>
<br>
**'access-list 1 permit 192.168.3.0 0.0.0.255'** "Next, create an access-list"
<br>
<br>
**'ip nat inside source list 1 pool champ overload'** "Assign the pool and access rule to interfaces with a nat statement" 
<br>
<br>
**'sh ip nat translations'** this command was used to view the NAT table 
<br>
<br>
3 I did not run into any problems in this lab, I jut don't really know what happened? I tried my best to grab some info on the commands and save it here. 
<br>
***
**No entry required here, but recording some of these commands might be useful in the future!**
<br>

***
---David Morgan---