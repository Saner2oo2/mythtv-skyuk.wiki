Download and install - tv_grab_dvb_plus ( https://github.com/Saner2oo2/tv_grab_dvb_plus )          
All credits to the original creators = https://github.com/silid/tv_grab_dvb_plus


sh bootstrap.sh          
make            
sudo make install           


clone the repo 

git clone https://github.com/Saner2oo2/mythtv-skyuk.git              
copy channels.conf to /etc/ (or elsewhere and edit the updateepg to point to it)                      
edit the updateepg file

nano updateepg

you need to unhash the lines that will work with your box, eg if using upstart "stop mythbackend" and "start mythbackend" or whatever your upstart script is.

you also need to edit the mythfilldatabase line to change the --sourceid. **THIS IS IMPORTANT!**

mysql -u mythtv -pmythtv mythconverg                  
select * from cardinput\G              
quit               

find your sourceid there.

so for example


mythfilldatabase --file --sourceid 1  --xmlfile "$today".sky.xml                     
or                    
mythfilldatabase --file --sourceid 4  --xmlfile "$today".sky.xml                  

so on and so forth.

import the channel sql's (or use the updateDB script to clean up a little)                   

eg..

mysql -u mythtv -pmythtv mythconverg < Music.sql                   
mysql -u mythtv -pmythtv mythconverg < Entertainment.sql                


run the messiest bash script you will see in a long time.

./updateepg

