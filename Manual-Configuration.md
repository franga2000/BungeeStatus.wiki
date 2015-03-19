**This requires knowledge of basic JSON and PHP syntax. It's recommended to use the admin page for everything except for the initial configuration.**

The configuration is split between three files:
* **config.php** stores your password
* **config.json** stores your settings
* **servers.json** stores your servers

###config.php:
```php
    'password' => 'CHANGE-THIS', //The password used to access the admin page
```

###config.json:
```json

{
    "columns": "<number of servers in a row (no quotes)>",
    "toolbar": "<position of the toolbar (top/bottom/none)>", 
    "title": "<the title to show on the first page)",
    "avatar_type": "<avatar type to use (2d/2d_helm/3d/3d_helm)>", 
    "session_fix": "<whether to use 3D or 2D avatars (true/false, no quotes)>"
}
```
###servers.json:
```json
[
  {
    "Name": "Server display name",
    "Adress": "Server adress",
    "Port": "Server QUERY port",
    "Description": "Description (optional)",
    "Offline_reason": "Reason shown when the server is offline (optional)"
  },
  {
    "Name": "Hub",
    "Adress": "127.0.0.1",
    "Port": 25570,
    "Description": "The server used for passing between servers"
  }
]
```
**Everything except the port MUST HAVE QUOTES!**

**Each item inside brackets ([] or {}) except the last one has to be followed by a comma (,)!**

Please test your config using a JSON parser (http://www.jsoneditoronline.org) before asking for help.
You probably forgot a comma somewhere :P

Since servers.json is included in the download, you can just modify the included one, but be careful when updating so you don't overwrite your current settings.