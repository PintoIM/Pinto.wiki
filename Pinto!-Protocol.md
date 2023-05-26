The Pinto! Messaging Protocol (PMSG) is the protocol used by Pinto!<br>
The current version (as of writting this, 26.5.2023) has a <u>p</u>rotocol <u>v</u>ersion <u>n</u>umber (PVN) of 0

# General Information
- Default port is 2407
- The connection takes place (as of writting this, UDP will be added later, but only for p2p) only on TCP
- The protocol currently has no encryption (this will also be addressed in future releases)

# Pinto! Server Listing
The Pinto! server listing is a web server that receives "heartbeats" (or pings) from Pinto! servers to show them in one convinient place<br>
![image](https://github.com/PintoIM/Pinto/assets/66838724/c818f15c-4cc8-415f-a919-c45ade7cbb5f)

All requests/responses are in JSON<br>
The reply from "servers.php" is as follows:<br>
```
[
{
	"name":"<the name of the server>",
	"ip":"<the public ip of the server>",
	"port":<the port the server is listening on>,
	"users":<the amount of users currently online>,
	"maxUsers":<the maximum amount of users that can join>,
	"expire":"<the exact time in UTC that the server will time out from the server list, format: YYYY-MM-DD hh:mm:ss>",
	"tags":"<the tags of the server, separated by "," with no space, the ones recognized by the server list are "official", however you can put anything here>"
},
{
	"name":"<the name of the server>",
	"ip":"<the public ip of the server>",
	"port":<the port the server is listening on>,
	"users":<the amount of users currently online>,
	"maxUsers":<the maximum amount of users that can join>,
	"expire":"<the exact time in UTC that the server will time out from the server list, format: YYYY-MM-DD hh:mm:ss>",
	"tags":"<the tags of the server, separated by "," with no space, the ones recognized by the server list are "official", however you can put anything here>"
},
...
]
```

Request template to "heartbeat.php":<br>
```
{
	"name": "<the name of the server>",
	"port": <the port the server is listening on>,
	"users": <the amount of users currently online>,
	"maxUsers": <the maximum amount of users>,
	"tags": "<the tags of the server>"
}
```
NOTE: The IP of the server is determined by the IP of the requester

Response template of "heartbeat.php":<br>
```
{
	"status": "<the status or Error>",
	"error": "<the error, if the status is not Error then this key doesn't exist>"
}
```