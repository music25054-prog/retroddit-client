# Re/tro/ddit
## About
Re/tro/ddit is a new and simple client of Reddit for Android 1.5+
## How it works
The client works on Redlib instances through server (you can create your local server and change servers in app).
## Servers and instances
In this moment, app has 2 official servers (one of them just redirects other) [here](https://retroddit-bridge.music25054.workers.dev/) and [here](https://retroddit-bridge.onrender.com/), but you can set up a local server: everything that you need is Node.js and server.js from [here](https://github.com/music25054-prog/retroddit-bridge). 
To set up your own server, you need to:
* Open PowerShell in the folder where server.js has been downloaded.
* Download Undici using the command `npm install undici` (if it is not already installed).
* Run `node server.js`

Instances update from instances.json in [Redlib-instances repository](https://github.com/redlib-org/redlib-instances).
## If server answers very long time
This is a characteristic of hosting a server via Render: on the free tier, after a period of inactivity, a "cold start" occurs, meaning the server's response may take significantly longer than it would following a "warm start."
## Acknowledgments
* [NNJSON](https://github.com/shinovon/NNJSON) library by nnproject
* [Redlib](https://github.com/redlib-org/redlib) and [Redlib-instances](https://github.com/redlib-org/redlib-instances)
* Special thanks for everyone who made Redlib and Redlib instances
