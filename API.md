# Sibyl API

This documents all the objects, functions, and variables in `sibylbot.py`.

## Class: SibylBot

A sub-class of `JabberBot` with convenient default functionality.

### Usage:

 - `SibylBot(username,password,rpi_ip=IP,kwargs)`

### Required args and kwargs:

 - `username` - XMPP username to use for server login
 - `password` - XMPP password to use for server login
 - `IP` - required kwarg in the format `'x.x.x.x'`

### Optional kwargs:

 - `nick_name` - a string to use in the XMPP MUC (default: `'Sibyl'`)
 - `only_direct` - when `True`, sibyl will only respond if its `nick_name` is in the message body (default: `True`)
 - `audio_dirs` - directories to search for audio files (default: `[]`)
 - `video_dirs` - directories to search for video files (default: `[]`)
 - `log_file` - file to use for errors and debug info (default: `/var/log/sibyl.log`)

## Function: xbmc

Builds a JSON-RPC request using the Python `requests` library and returns the response. Usage: `result = xbmc(ip,method,params)`.

### Required parameters:

 - `ip` - a string for the IP address of the web server to query in the form `'x.x.x.x'`
 - `method` - a string containing a valid XBMC JSON-RPC query

### Optional parameters:

 - `params` - a dict of additional parameters to send in the JSON-RPC call (default: `None`)

### Returns:

 - `result` - the JSON-RPC response as a dict

## Function: xbmc_active_player

Convenience method to get the id of the currently active player.

### Usage:

 - `pid = xbmc_active_player(ip)`

### Required parameters:

 - `ip` - a string for the IP address of the web server to query in the form `'x.x.x.x'`

### Returns:

 - `pid` - `0` for audio, `1` for video, `2` for picture, `None` if nothing playing

## Function: time2str

Convert a JSON-RPC time response from a dict to a str.

### Usage:

 - `s = time2str(t)`

### Required parameters:

 - `t` - a `Global.Time` of the form `{'hours':a,'minutes':b,'seconds':c,'milliseconds':d}`

### Returns:

 - `s` - a string of the form `mm:ss` or `hh:mm:ss`

## Function: rlistdir

List all sub-directories of the given local directory.

### Usage:

 - `dirs = rlistdir(path)`

### Required parameters:

 - `path` - a local directory to traverse

### Returns:

 - `dirs` - a list of all sub-directories found in `path`

## Function: rlistfiles

List all files in all sub-directories of the given local directory.

### Usage:

 - `files = rlistfiles(path)`

### Required parameters:

 - `path` - a local directory to traverse

### Returns:

 - `files` - a list of all files in all sub-directories in `path`

## Function: rsambadir

List all sub-directories of the given samba directory.

### Usage:

 - `dirs = rsambadir(path)`

### Required parameters:

 - `path` - a samba directory to traverse (example: `'smb://THESCHWA/videos'`)

### Returns:

 - `dirs` - a list of all sub-directories found in `path`

## Function: rsambafiles

List all files in all sub-directories of the given samba directory.

### Usage:

 - `files = rsambafiles(path)`

### Required parameters:

 - `path` - a samba directory to traverse (example: `'smb://THESCHWA/videos'`)

### Returns:

 - `files` - a list of all files in all sub-directories in `path`

## Function: checkall

Make sure that the list of names matches the given string.

### Usage:

 - `match = checkall(terms,s)`

### Required parameters:

 - `terms` - list of strings to check for in `s`
 - `s` - string to check against `terms`

### Returns:

 - `match` - `True` only if all strings in `terms` are found in `s` and all strings in `terms` starting with `-` are not found in `s`, ignoring case. Otherwise returns `False`.