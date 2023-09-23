> [!NOTE]  
> This page is outdated and needs a refresh

The Pinto! Messaging Protocol (PMSG) is the protocol used by Pinto!<br>
The current version (as of writting this, 26.5.2023) has a <u>p</u>rotocol <u>v</u>ersion <u>n</u>umber (PVN) of 0

# General Information
- Default port is 2407
- The connection takes place (as of writting this, UDP will be added later, but only for p2p) only on TCP
- The protocol currently has no encryption (this will also be addressed in future releases)
- The protocol data is big endian

# Pinto! Server Listing
The Pinto! server listing is a web server that receives "heartbeats" (or pings) from Pinto! servers to show them in one convinient place<br>
All requests/responses are in JSON<br>
![image](https://github.com/PintoIM/Pinto/assets/66838724/c818f15c-4cc8-415f-a919-c45ade7cbb5f)

Response template from "servers.php"<br>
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
}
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

Response template from "heartbeat.php":<br>
```
{
	"status": "<the status or Error>",
	"error": "<the error, if the status is not Error then this key doesn't exist>"
}
```

Possible (official) responses from "heartbeat.php":<br>
<table>
  <tr>
    <th>HTTP Status Code</th>
    <th>Status</th>
    <th>Error</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>200</td>
    <td>Created server</td>
    <td>N/A</td>
    <td>When a server entry has been created</td>
  </tr>
  <tr>
    <td>200</td>
    <td>Updated server</td>
    <td>N/A</td>
    <td>When the existing server entry has been updated</td>
  </tr>
  <tr>
    <td>400</td>
    <td>Error</td>
    <td>Bad request</td>
    <td>When the specified POST data is invalid/incomplete</td>
  </tr>
  <tr>
    <td>403</td>
    <td>Error</td>
    <td>Unauthorized</td>
    <td>When you try to use the tag "official" without being on the allow list</td>
  </tr>
  <tr>
    <td>405</td>
    <td>Error</td>
    <td>Bad HTTP method</td>
    <td>When you don't perform a POST request</td>
  </tr>
  <tr>
    <td>500</td>
    <td>Error</td>
    <td>Unable to {OPERATION}</td>
    <td>When the attempted operation fails</td>
  </tr>
</table>

For more information, visit [the server listing software source code](https://github.com/PintoIM/PintoServerListing)

# Packet structure
PMSG \<SIZE\> \<ID\> \<DATA\>

- PMSG: The packet header
- <SIZE>: An integer sent as 4 bytes
- <ID>: An integer sent as 4 bytes
- <DATA>: The data of the packet sent (can be absent)

NOTE: If the size doesn't exactly match the data sent, data corruption will occur (waiting for data or reading too much, inevitability reading other packets incorrectly)

# Pinto Token Acquire Protocol (PTAP)

PTAP is the protocol used by Pinto to acquire an authentication token
PTAP servers listen on the same port (and has the same details as PMSG) as the normal server but require clients to send byte 0xDF to identify themselves

A normal PTAP procedure follows the following steps:
- Client (c) connects to the server (s)
- C -> S: 0xDF (identification byte)
- S -> C: 0xFF (identification byte)
- C -> S: 0x1cZXhhbXBsZTpwYXNzd29yZDpiMS4w (data size + data encoded as base64, in this case the data is example:password:b1.0 as in username:password:client version)
- S -> C: 0x58ZXhhbXBsZS4xNjkwMjA4ODQxMjE1LjAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAw (data size + data encoded as base64, in this case the data is example.1690208841215.00000000000000000000000000000000000000000000 as in username.login time in unix milis.random sequence decided by the server)
- Client disconnects

An example sequence with an error result:
- Client (c) connects to the server (s)
- C -> S: 0xDF (identification byte)
- S -> C: 0xFF (identification byte)
- C -> S: 0x1cZXhhbXBsZTpwYXNzd29yZDpiMS4w (data size + data encoded as base64, in this case the data is example:password:b1.0 as in username:password:client version)
- S -> C: 0x20ZXJyb3IuaW52YWxpZF91c2VybmFtZQ== (data size + data encoded as base 64, in this case the data is error.invalid_username as in error.errorinfo)
- Client disconnects

The following errors are valid:
- invalid_username (the requested username is invalid)
- invalid_password (the requested username is valid, but the provided password wasn't)
- outdated_client (the specified client version is outdated and unsupported by the server) (note to custom clients: please do not spoof this entry to a newer version to allow logging in with older networking and properly update the code before changing this entry)
- server_error (something went wrong on the server side, nothing you can do about this)



