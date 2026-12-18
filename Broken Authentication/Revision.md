##### Enumerating Usernames
Using the following wordlist according to the module.
```
xato-net-10-million-usernames.txt
```


##### Password Brute Forcing
```
grep '[[:upper:]]' /opt/useful/seclists/Passwords/Leaked-Databases/rockyou.txt | grep '[[:lower:]]' | grep '[[:digit:]]' | grep -E '.{10}' > custom_wordlist.txt
```

```
awk 'length($0) >= 10 && /[a-z]/ && /[A-Z]/ && /[0-9]/' /opt/useful/seclists/Passwords/Leaked-Databases/rockyou.txt > custom_wordlist.txt
```

##### Brute-Forcing Password Reset Tokens

![[Pasted image 20261214065405.png]]

### Authentication Bypass

##### Via Direct Access
**Concept:** Access a protected page directly without logging in.

**Exploitation steps (Burp Suite):**

1. Identify a protected endpoint, e.g. `/admin.php`.
    
2. Access it without authentication.
    
3. Intercept the response in Burp Suite.
    
4. Check if the response is `302 Found` but contains the protected page's HTML in the response body.
    
5. Right-click the request → **Do intercept → Response to this request**.
    
6. Change the response status code:
    
    - `302 Found` → `200 OK`
        
    
7. Click **Forward** to display the protected page in the browser.
    

**Why does it work?**

The application redirects unauthenticated users but doesn't stop PHP execution.

Vulnerable code:

```
if(!$_SESSION['active']) {
    header("Location: index.php");
}
```

`header()` sends a redirect but does not terminate script execution. The protected HTML is still returned in the response.

**Fix:**

```
if(!$_SESSION['active']) {
    header("Location: index.php");
    exit;
}
```

`exit` stops execution, preventing protected content from being included in the response.

**Key thing to look for:** `302` response + protected HTML in response body.

Exam takeaway

Don't just check the HTTP status code. Inspect the response body for leaked protected content.


