## Supported commands: 
* **client <id>** - Connect to a remote client
* **destroy** - Remove Apollo from all client systems
* **execute <command>** - Execute a command on a client
* **help** - Displays this lovely table
* **kill** - Kill the client connection 
* **list** - List all connected clients
* **quit** - Exit the server and keep all clients alive
* **scan <ip>** - Scan top 25 TCP ports on a single host
* **survey** - Run a system survey

## Supported Linux/Unix commands: 
* cat
* ls
* pwd
* unzip
* wget

## Start server on custom port:
To start Apollo server on a custom port (Default is 34463) add the `-p <port no>` syntax when starting the server. 

### Example: 
`./apollo_server.py -p 80`