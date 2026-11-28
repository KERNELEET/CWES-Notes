To complete this Skills Assessment, you will need to apply the multitude of tools and techniques showcased throughout this module. All fuzzing can be completed using the `common.txt` SecLists Wordlist, found at `/usr/share/seclists/Discovery/Web-Content` on Pwnbox, or via the SecLists GitHub.

#### Solution
First I ran ffuf 
```
ffuf -w /usr/share/dirb/wordlists/common.txt -u 154.57.164.72:36173/FUZZ
```

Found /admin but could not access. 
```
ffuf -w /usr/share/dirb/wordlists/common.txt -u 154.57.164.72:36173/admin/FUZZ
```

Could not find anything so then I tried to do it with extensions.
```
ffuf -w /usr/share/dirb/wordlists/common.txt -u http://154.57.164.72:36173/admin/FUZZ -e .php,.html,.txt,.bak,.js -v 
```

Found panel.php

![[Pasted image 20261121115139.png]]

This accepts some kind of parameter so let's try to intercept this in burp to see what's behind.

```
ffuf -w /usr/share/dirb/wordlists/common.txt -u "http://154.57.164.72:36173/admin/panel.php?accessID=FUZZ" -fs 58
```
![[Pasted image 20261121115813.png]]

Using that parameter /panel.php?accessID=getaccess
Gave me 
```
Head on over to the fuzzing_fun.htb vhost for some more fuzzing fun!
```

Then I tried finding more vhosts of the vhosts
```
gobuster vhost -u http://fuzzing_fun.htb:36173 -w /usr/share/seclists/Discovery/Web-Content/common.txt --append-domain | grep "Status: 200"
```
I got 
hidden.fuzzing_fun.htb

Added that into /etc/hosts

![[Pasted image 20261121120946.png]]

```
ffuf -u http://hidden.fuzzing_fun.htb:36173/godeep/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -recursion
```

![[Pasted image 20261121121453.png]]
