```
curl -s http://drupal-qa.inlanefreight.local/CHANGELOG.txt | grep Drupal

```
The first answer has to be my version number so that was the answer.

# Attacking Drupal

So I need to read a flag for that I need webshell to read files. For a webshell I am going to be using a logged in user.
Since my version is 7.30
```
## Drupalgeddon

As stated previously, this flaw can be exploited by leveraging a pre-authentication SQL injection which can be used to upload malicious code or add an admin user. Let's try adding a new admin user with this [PoC](https://www.exploit-db.com/exploits/34992) script. Once an admin user is added, we could log in and enable the `PHP Filter` module to achieve remote code execution.
```

Using that I made a user kernel:kernel


![[Pasted image 20261008061710.png]]
Enabled the PHP filter script. Now I can finally put my shell.
![[Pasted image 20261008061823.png]]
Now upon accessing this node 3 

![[Pasted image 20261008063031.png]]

![[Pasted image 20261008063054.png]]

Now I will try to read this flag.
```
curl -s "http://drupal-qa.inlanefreight.local/node/3?dcfdd5e021a869fcc6dfaef8bf31377e=cat%20/var/www/drupal.inlanefreight.local/flag_6470e394cbf6dab6a91682cc8585059b.txt"

```
