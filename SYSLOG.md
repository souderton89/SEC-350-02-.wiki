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

