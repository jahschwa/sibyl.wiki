This is a very simple socket interface for sibyl. Unlike the CLI, you can use
this if sibyl is running as a daemon.

## Requirements

A command line environment with a working python 2 installation. Simply execute
`python run.py` and wait for the prompt to appear.

## Config

### Required

 - `protocols` - include `socket`

### Optional

 - `socket.port` - port to listen on (default: 8767)
 - `socket.internet` - if True, listen for external connections (default: False)

## Notes

This starts a basic, threaded `socket` server inside sibyl. You can then use
`client.py` to connect to the server and issue commands.

## Credits

 - Author: [TheSchwa](https://github.com/TheSchwa)
