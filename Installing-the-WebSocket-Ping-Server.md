This guide will show you how to install the WebSocket ping server, if you prefer it over the HTTP ping method

### Prerequisite
* NodeJS Installed
* Valid SSL Certificates for the Reverse Proxy, If you don't have one, get it from Let's Encrypt for free


### How to Install

```bash
git clone https://github.com/calvinalx/ping
cd ping/server/
node index.js
```

You should run it inside a screen so the process can stay active if you close the terminal. Save this file in the same folder as the `index.js` and then run it with screen `./run.sh`

```bash
#!/bin/sh

while :
do
    node index.js
    sleep 2

done
```

### Example of Nginx Reverse Proxy
https://stackoverflow.com/questions/12102110/nginx-to-reverse-proxy-websockets-and-enable-ssl-wss