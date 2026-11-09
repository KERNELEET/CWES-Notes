To break into any website we first need to discover what is it based on. 

```
curl -s webadress | grep Joomla
```
Sometimes we can also read through
```
curl webadress/README.txt 
```
In certain cases we can also find it through Javascript. 
-media/system/js/
-adminstrator/manifests/files/joomla.xml
-plugins/system/cache/cache.xml

Or we can use the tool known as droopescan ( NEW )
JoomlaScan (Bit outdated but it can help us finding the directories)

## Task
Fingerprint the Joomla version in use on http://app.inlanefreight.local (Format: x.x.x)!!!

EZ


## 2nd Task
![[Pasted image 20261007070518.png]]
passwords = last pic in module wordlist which goes like http default something.
