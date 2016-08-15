This is probably the most common messaging standard of the modern day. Google
and Facebook actually used this protocol before moving to their own proprietary
protocols.

## Requirements

This protocol requires the `xmpppy` package. You can get it in a number of ways.

 - Ubuntu/Debian - `sudo apt-get install python-xmpp`
 - Via pip - `sudo pip install xmpppy`
 - From source - [SourceForge project](http://xmpppy.sourceforge.net/)
 - Git repo - [normanr/xmpppy](https://github.com/normanr/xmpppy)

## Config

### Required

 - `username` - the JID for Sibyl to use (without resource)
 - `password` - the account's password

### Optional

 - `resource` - Sibyl's resource (default `'sibyl'`)
 - `server` - the server to connect to (default is inferred from `username`)
 - `port` - the port to connect to (default `5222`)
 - `priv_domain` - if `True`, only accept subscriptions from the domain in `username` (default False)
 - `ping_freq` - how often to ping the server in seconds (default `60`, disabled `0`)
 - `ping_timeout` - how long to wait for a ping response (default `3`)
 - `xmpp_debug` - if `True` print `xmpppy` debug info to the terminal (default `False`)

## Servers

 - Prosody
 - OpenFire
 - ejabberd

## Clients

 - Pidgin (Linux/Windows/Mac)
 - Conversations (Android)
 - Monal (iOS)

## Credits

 - Author: [TheSchwa](https://github.com/TheSchwa)
 - JabberBot: [Thomas Perl](https://sourceforge.net/projects/pythonjabberbot/)
