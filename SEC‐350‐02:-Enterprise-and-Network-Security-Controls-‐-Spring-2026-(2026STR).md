Set RW01-Hamed 
Wheel does not work in ubuntu

<img width="1036" height="304" alt="image" src="https://github.com/user-attachments/assets/3e5793dc-8238-4109-a1e3-59dde9c593b0" />


You must do 
``sudo usermod -aG sudo hamed``
Use sudo to change password 

FW01-Hamed
Changing hostname

``configure``
``set system host-name fw1-yourname``
``commit``
``save``
``exit ``
 
Description for interfaces you have to do it for all 3 

``configure``
``set interfaces ethernet eth0 description SEC350-WAN``
``commit``
``save``
``Exit``
<img width="420" height="448" alt="image" src="https://github.com/user-attachments/assets/89b6f516-0ca8-4061-873b-f8b3b02b0814" />


``set interfaces ethernet eth1 address IPADDRESS/MASK``    Make sure its IP and CIDR  

Example
<img width="1261" height="65" alt="image" src="https://github.com/user-attachments/assets/6c6f6e7a-d292-46e0-9cbc-1465a3f66edb" />

If you need to delete: type bellow


Set the router for the internet 



WEB01
Web01 is a Rocky Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29.  Ensure web01’s network adapter is on the SEC350-DMZ Network.

Web01 is a Rocky and its the DMZ
This it what it should look like



You will need to tell welling web01 to connect to the FW DMZ interface to web 
And the rules bellow needs to be set.



You should be able to ping 8.8.8.8 from the web 01

