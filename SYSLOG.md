## On the log server 

Make sure the log ports are open

``firewall-cmd --permanent --add-port=514/udp``

``firewall-cmd --permanent --add-port=514/tcp``

``firewall-cmd --reload``


``nano /etc/rsyslog.con``
and uncomment these 


<img width="521" height="168" alt="image" src="https://github.com/user-attachments/assets/b52d35ba-ade3-43de-a8b7-2e67f9e84bb3" />


##rsyslog may not be installed and running on log01. If rsyslog is not present, figure out how to install it.