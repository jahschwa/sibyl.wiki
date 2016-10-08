You've probably only heard of this if you're already a bit of a techie, but it's
a pretty neat protocol. Since it's not mature yet, there might be significant
changes to `protocols/sibyl_matrix.py` without warning.

## Requirements

This protocol requires the `matrix-client` package. You can get it in a few ways.

 - Via pip - `sudo pip install matrix-client`
 - Git repo - [matrix-org/matrix-python-sdk](https://github.com/matrix-org/matrix-python-sdk)

## Config

### Required

 - `protocols` - include `matrix`
 - `matrix.username` - user name for login
 - `matrix.password` - the account's password
 - `matrix.server` - your homeserver address

## Servers

 - Synapse

## Clients

 - Vector (Web/Android/iOS)

## Credits

 - Author: [jfrederickson](https://github.com/jfrederickson)
