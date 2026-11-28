WHOIS
![[Pasted image 20261119205315.png]]


Subdomain Fuzzing
```
dnsenum --enum inlanefreight.com -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -r
```

#### Zone Transfer
```
dig axfr @nsztm1.digi.ninja zonetransfer.me
```
The `@` tells `dig` which DNS server it should send the query to.
**Ask the DNS server at 10.129.42.195 to provide the complete DNS zone for inlanefreight.htb.**


#### Virtual Host (vHOSTS)
So what ive understood so far is vhosts are indeed like sub-domains but they are configured differently. 
Let's say your site/server is 10.10.10.1
You want to host 3 websites on same server. 
abc.com
def.com.... 
When you visit abc.com how does the browser knows not to visit def.com? Because they all point to the same ip address.
That is where vhost are used.
vhost parameter is added in your http request so when you visit a certain website the vhost is added in your request and you visit that site only instead of others.
- `Subdomains`: These are extensions of a main domain name (e.g., `blog.example.com` is a subdomain of `example.com`). `Subdomains` typically have their own `DNS records`, pointing to either the same IP address as the main domain or a different one. They can be used to organise different sections or services of a website.
- `Virtual Hosts` (`VHosts`): Virtual hosts are configurations within a web server that allow multiple websites or applications to be hosted on a single server. They can be associated with top-level domains (e.g., `example.com`) or subdomains (e.g., `dev.example.com`). Each virtual host can have its own separate configuration, enabling precise control over how requests are handled.


```
e1ghtynine@htb[/htb]$ gobuster vhost -u http://<target_IP_address> -w <wordlist_file> --append-domain
```

`/usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt`

```
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt -u http://154.57.164.73:39163/ -H "Host: FUZZ.inlanefreight.htb" -ac
```

#### Fingerprinting
Use Nikto.

#### Web Archives
-Way Back Machine

#### Automated Recon
![[Pasted image 20261119222747.png]]


