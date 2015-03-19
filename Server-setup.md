In order for the app to get the status and player list of your servers, you need to enable [Minecraft Query](http://wiki.vg/Query) on your server and give the web server access to it's port (if it's on a different machine).

###server.properties
```
enable-query=true
query.port=<any port here (can be the same as server port)>
```