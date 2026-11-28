HTTP is an application level protocol if we are considering OSI Layers. 

->Default HTTP PORT = 80
![[Pasted image 20261114110213.png]]


##### cURL
is an cli tool that supports HTTP and other protocols.

Basic HTTP Request
```
curl target
```

-> -O flag to download file through cURL
-> -s flag to silent the status
-> -k flag to skip SSL certificate/validity
-> -v flag also known as verbose flag because cURL also helps us in request and response 
-> -I flag will show response header that too only HEAD
-> -i flag will display both headers and the response body(html)
-> -A flag sets User-Agent
-> -X flag use for POST
-> -L flag for redirection


HTTPS Default Port -> 443

HTTP Request
![[Pasted image 20261114111148.png]]

##### HTTP Headers

General Headers:-
Used in both request and response of HTTP. They are used to describe the message rather than its content.
==🟡.Date = Holds the date and time at which the message was originated.==
==🟡.Connection = Can be either CLOSE or KEEP ALIVE. Close means that connection will be terminated meanwhile the keep alive header indicates that the connection should remain open.==
==🟡.Cache-Control = Controls whether and how the message may be cached by browsers and intermediate proxies. From a security standpoint, responses containing sensitive data (session tokens, personal information) should set `no-store` so that data isn't written to disk or shared caches.==

Entity Headers:-
Used in both request and response headers. They are used to describe the content. They can be found in PUT and POST requests.
==🟡.Content-Type = Used to describe what type of data is being transferred can be either html/text, application/json etc.== 
==🟡.Content-Length = Holds the size of entity that is being passed in BYTES.==
==🟡.Content-Encoding = Data can undergo multiple transformations before reaching the destination.==
==🟡.Transfer-Encoding = lets a server send data in small, numbered pieces instead of all at once.==
==🟡.Boundary = Content-Type: multipart/form-data; boundary=b4e4fbd93540 = A parameter of the `Content-Type` header, rather than a standalone header, used as a marker to separate content when a message contains more than one part, such as a multipart form submission. The boundary value is then used as `--b4e4fbd93540` to separate the different parts of the form.==

Request Headers:-
==🟡.Host: = Used to specify where request is going from.==
==🟡.User-Agent: = Can reveal alot of information about client such as os, browser etc.==
==🟡.Referer: = Denotes where the request is coming from. You went to google.com then from google.com to clicked on wikipedia so now you referer is google.==
==🟡.Accept: = Tells what type of media is client accepting.==
==🟡.Cookie: = contains cookie-value pair in the format of name=value. Acts as identifier.==
==🟡.Authorization: = The `Authorization` header is how a client proves its identity to a server on every single request.==
==🟡.X-Forwarded-For: = - If the request passes through a second proxy (`198.51.100.17`), that proxy appends the previous IP to the list, resulting in `X-Forwarded-For: 203.0.113.195, 198.51.100.17`. header identifies the original IP address of a user connecting to a web server through a proxy or load balancer==

Response Headers:-
.Server: = Tells server version the http using or working on.
.Set-Cookie: = Sends cookie (name=value) to the user for any future use or anything like that.
.WWW-Authenticate: = The server blocks access with a `401 Unauthorized` response and attaches the `WWW-Authenticate` header to explain what kind of credentials it expects.

#### Request Methods

->GET
->POST
->HEAD
->PUT
->DELETE
->OPTIONS
->PATCH
![[Pasted image 20261114115537.png]]
![[Pasted image 20261114115554.png]]
