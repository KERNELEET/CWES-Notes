To complete the skills assessment, answer the questions below. You will need to apply a variety of skills learned in this module, including:
- Using `whois`
- Analysing `robots.txt`
- Performing subdomain bruteforcing
- Crawling and analysing results
Demonstrate your proficiency by effectively utilizing these techniques. Remember to add subdomains to your `hosts` file as you discover them.

vHosts needed for these questions:
- inlanefreight.htb


#### Solution
So first of all I will map the target to the given virtual host in etc/hosts.

```
curl -I http://inlanefreight.htb:40298
```

```
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt -u http://154.57.164.79:40298/ -H "Host: FUZZ.inlanefreight.htb" -ac
```
Gave me vhost web1337 so adding that into /hosts

Then visited web1337.inlanefreight.htb/robots.txt
Saw admin_h1dd3n
Then I visited 
web1337.inlanefreight.htb/admin_h1dd3n
Got the api key
![[Pasted image 20261119233425.png]]

# IMPORTANT !!! VHOSTS CAN HAVE THIER OWN VHOSTS!!!!

discovered thru gobuster that the target web1337.inlanefreight.htb have one more vhost as dev.web1337.inlanefreight.htb
![[Pasted image 20261119233850.png]]