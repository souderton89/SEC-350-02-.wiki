## On the log server 

Make sure the log ports are open

``firewall-cmd --permanent --add-port=514/udp``

``firewall-cmd --permanent --add-port=514/tcp``

``firewall-cmd --reload``


``nano /etc/rsyslog.con``
and uncomment these 


<img width="521" height="168" alt="image" src="https://github.com/user-attachments/assets/b52d35ba-ade3-43de-a8b7-2e67f9e84bb3" />

once it's completed 

``reboot``

``netstat -tupan | grep 514`` 

Make sure port is listening 


<img width="665" height="143" alt="image" src="https://github.com/user-attachments/assets/b63a6923-ff5b-4963-b183-8ddb01101137" />


## rsyslog may not be installed and running on log01. If rsyslog is not present, figure out how to install it.

## On Client WEB01

Create the following file: /etc/rsyslog.d/sec350.conf and restart rsyslog on web01


<img width="682" height="42" alt="image" src="https://github.com/user-attachments/assets/c08699dc-742f-4d7f-8be2-cbdbaa172a52" />

## Bellow is the explanation of the above command 
``
💡 the line in sec350.conf means:
user=syslog facility
notice=syslog priority
@=UDP, @@ means TCP, so we are only going to send UDP
172.16.50.5=Remote Syslog Server``

## Run the bellow command on the log server LOG01

this will show incoming logs from WEB01

``sudo tail -f the /var/log/messages``

<img width="819" height="279" alt="image" src="https://github.com/user-attachments/assets/187da9bb-c85b-4832-a948-c32704b7c464" />

## on the WEB01 run

logger -t test <what Ever the message is>

<img width="483" height="42" alt="image" src="https://github.com/user-attachments/assets/b55ddeb0-837b-40b6-90d0-6d3d661f7782" />



https://app.diagrams.net/#G1OggBadDAhAg22VLc18fqspQhbc3P3gkq#%7B%22pageId%22%3A%22HGdGVCfENq-A5st4Z69z%22%7D 
