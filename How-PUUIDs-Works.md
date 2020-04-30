# Player Data
The primary focus of PUUIDs is getting and storing data on individual players asynchronously. When a player joins your server, PUUIDs will immediately create a **Data File** for them. This file by default stores the following values:
* UUID
* IP Address
* Logoff Time (System Millisecond Time Recorded)
* Username
* Total Time Played (in seconds)
Here what a default player file looks like:
```UUID: 6191ff85-e092-4e9a-94bd-63df409c2079
IP: 12.345.678.90
Username: zach_attack
Last-On: 1587855153569
Time-Played: 0
```
All of these values can be retrieved like so:
* **Get UUID from Name:** `PUUIDs.getUUID(`_player username_`);`
* **Get Name from UUID:** `PUUIDs.getName(`_player uuid_`);`
* **Get IP:** `PUUIDs.getIP(`_player uuid_`);`
* **Get Logoff Timestamp:** `PUUIDs.getLastOn(`_player uuid_`);`
* **Get Time Played:** `PUUIDs.getPlayTime(`_player uuid_`);`
It's important to note that all UUIDs sent through PUUIDs must be as a string. All PUUIDs methods will use a UUID with the exception of the `.getUUID` method, which requires a username.