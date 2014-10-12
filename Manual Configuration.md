**This requires knowledge of basic JSON and PHP syntax. It's recommended to use the admin page for everything except for the initial configuration.**

The configuration is split between two files:
* **config.php** stores your settings
* **servers.json** stores your servers.

config.php:
```php
    'password' =>       'CHANGE-THIS', //The password used to access the admin page
    'columns' =>        2, //The number of columns of serverson the main page
    'player_columns'=>  2, //The number of columns of playerson the server page
    'nojava' =>         false, //The number of columns of playerson the server page
    'toolbar' =>        "top" //Location of the toolbar
```
servers.json:
```json
{
  "servers": [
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
}
```
**Everything except the port MUST HAVE QUOTES!**

**Each item inside brackets ([] or {}) except the last one has to be followed by a comma (,)!**

Please test your config using a JSON parser (http://www.jsoneditoronline.org) before asking for help.
You probably forgot a comma somewhere :P

Since servers.json is included in the download you can just modify the included one, but be careful when updating so you don't overwrite yout current settings.