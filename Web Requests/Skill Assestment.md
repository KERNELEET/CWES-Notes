CRUD API
### First, try to update any city's name to be 'flag'. Then, delete any city. Once done, search for a city named 'flag' to get the flag.


So first I will use API Read Method (HTTP GET) to see all the citys and all so I know which one to edit and what parameters are there to be edited.

```
curl 154.57.164.72:40948/api.php/city | jq
```
![[Pasted image 20261115025956.png]]
Let's go with the first one.

So now I need to update city name London to the flag for that I will use UPDATE API METHOD (PUT HTTP)

```
curl -X PUT 154.57.164.72:40948/api.php/city/london -d '{"city_name":"flag", "country_name":"htb"}' -H 'Content-Type: application/json'
```

Now I have to delete any city so I will delete Leeds. 
API METHOD DELETE (HTTP DELETE)

```
curl -X DELETE target/api.php/city/leeds
```

Now I will search for city flag
```
curl target/api.php/city/flag
```

![[Pasted image 20261115030826.png]]
