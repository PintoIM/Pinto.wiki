> [!WARNING]
> This page is currently very poorly written, and lacks a lot of details!<br>

The Pinto! Messaging Protocol (PMSG) is the protocol used by Pinto!<br>
The current version (as of writting this, 12.10.2023) has a <u>p</u>rotocol <u>v</u>ersion <u>n</u>umber (PVN) of 3

# General Information
- Default port is 2407
- The connection takes place on TCP and on UDP (only for calls, they are not documented tho)
- The protocol currently has AES-256 encryption (the key is shared by RSA)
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

# Handshaking
When the client connects to the server, the server sends: the RSA public key size (32-bit BE integer as 4 bytes) + RSA public key<br>
It's the client's job to verify the RSA public key and then continue handshaking<br>
The client then generates an AES instance using a 256-bit key in CBC mode with PKCS7/PKCS5 padding<br>
Then the client encrypts the AES key using the RSA public key and sends: the encrypted AES key length + the encrypted AES key<br>
After that, the packets start flowing<br>

# Structure of a packet
PMSG \<IV:16\> \<EDS:4\> \<ED:EDS\>

- PMSG: The packet header
- IV: The random IV used (16 bytes)
- EDS: The size of the encrypted data (32-bit BE integer as 4 bytes)
- ED: The encrypted data (EDS)

# Structure of the encrypted data
\<ID\> \<DATA\>
- ID: The packet ID (32-bit BE integer as 4 bytes)
- DATA: The data of the packet sent (can be absent)
