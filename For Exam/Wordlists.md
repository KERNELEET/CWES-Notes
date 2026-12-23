General rule: start small and fast, escalate wordlist size only if the small one misses things.

**common.txt → raft-medium covers 90% of CTF boxes.**

/usr/share/seclists/:

Web directory/path bruteforce

- First pass: Discovery/Web-Content/common.txt (~4.7k)
    
- Second pass: Discovery/Web-Content/raft-medium-directories.txt (~30k)
    
- Last resort: Discovery/Web-Content/directory-list-2.3-medium.txt (~220k)
    

 Web files (with extensions)

- Discovery/Web-Content/raft-medium-files.txt
    
- Add -e php,txt,html,bak in ffuf to append extensions
    

 Parameter fuzzing (GET/POST param names)

- Discovery/Web-Content/burp-parameter-names.txt
    
- Discovery/Web-Content/raft-medium-words.txt
    

Virtual host / subdomain fuzzing

- Discovery/DNS/subdomains-top1million-5000.txt (fast first pass)
    
- Discovery/DNS/subdomains-top1million-20000.txt (deeper)
    

Username enumeration

- Usernames/xato-net-10-million-usernames.txt
    
- Usernames/Names/names.txt
    

Password spraying

- Passwords/Common-Credentials/10-million-password-list-top-1000.txt
    
- Passwords/Leaked-Databases/rockyou.txt
    

API endpoint fuzzing

- Discovery/Web-Content/api/objects.txt
    
- Discovery/Web-Content/swagger.txt