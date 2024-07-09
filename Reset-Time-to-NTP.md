w32tm /query /status


net stop w32time


w32tm /config /syncfromflags:manual /manualpeerlist:"0.us.pool.ntp.org,1.us.pool.ntp.org,2.us.pool.ntp.org,2.us.pool.ntp.org"


w32tm /config /reliable:yes


net start w32time


w32tm /query /configuration



I used the command below and it worked perfect:

w32tm /config /manualpeerlist:time.windows.com /syncfromflags:manual /reliable:yes /update

w32tm /query /status


w32tm /resync