BungeeStatus comes with a GET/POST based API. Here are some examples of how to use it:

##General stuff
Commonly used variables:
* **server** - The server ID. It can be found by clicking on the server and copying it from the URL (.../?id=**0**)
* **hash** - MD5 encoded password (set in **config.php**). To encode it use http://md5.cz/ or any other way to encode a string to MD5

## Offline reason
To change the offline reason, send the folowing to the **/API/offline.php** page:
* **reason** - The offline reason you want to set
* **server** - The ID of the server you want to set it for
* **hash** - MD5 encoded password set in **config.php**

GET example:

`http://example.com/BungeeStatus/?server=1&reason=Server on schedled backup&hash=482c811da5d5b4bc6d497ffa98491e38`

Of course, GET requests must be URL-encoded.