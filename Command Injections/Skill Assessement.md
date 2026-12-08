![[Pasted image 20261129060602.png]]


```
GET /index.php?to=tmp%26$(rev<<<'tac')${IFS}${PATH:0:1}flag.txt&from=605311066.txt&finish=1&move=1 HTTP/1.1
```







# TIPS 
First Identity the vulnerable point
It does not have to be necessarily POST request. It can be GET request aswell. 
The site did say Malicious request initially when I was trying to move the file. in the from parameter there was
tmp%2Fabc.txt
%2F represents the / meaning it was blacklisted. When I removed that it went away.
Then I used to parameter as my injection point.
after tmp i tried many payloads 
%0a
%7c
So on... Each gave me error which was malicious request meaning they were blacklisted.
