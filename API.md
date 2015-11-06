This documents all the objects, functions, and variables in `sibylbot.py`.

Classes:

 - [SibylBot](#class-sibylbot)

Functions:

 - [xbmc](#fun-xbmc)
 - [xbmc_active_player](#fun-xbmc_active_player)
 - [time2str](#fun-time2str)
 - [rlistdir](#fun-rlistdir)
 - [rlistfiles](#fun-rlistfiles)
 - [rsambadir](#fun-rsambadir)
 - [rsambafiles](#fun-rsambafiles)
 - [checkall](#fun-checkall)
 - [list2str](#fun-list2str)

# <a name="class-sibylbot"></a>Class: SibylBot

A sub-class of `JabberBot` with convenient default functionality.

### Usage:

 - `SibylBot(username,password,rpi_ip=IP,kwargs)`

### Required args and kwargs:

 - `username` - XMPP username to use for server login
 - `password` - XMPP password to use for server login
 - `rpi_ip` - required kwarg in the format `'x.x.x.x'`

### Optional kwargs:

 - `nick_name` - a string to use in the XMPP MUC (default: `'Sibyl'`)
 - `only_direct` - when `True`, sibyl will only respond if a message begins with its `nick_name` (default: `True`)
 - `audio_dirs` - directories to search for audio files (default: `[]`)
 - `video_dirs` - directories to search for video files (default: `[]`)
 - `log_file` - file to use for errors and debug info (default: `'/var/log/sibyl.log'`)
 - `lib_file` - file to use to store the pickled library (default: `'sibyl_lib.pickle'`)
 - `bm_file` - file to use for storing bookmarks in plaintext (default: `'sibyl_bm.txt'`)
 - `note_file` - file to use for storing notes in plaintext (default: `'sibyl_note.txt'`)
 - `max_matches` - max number of matches to return when searching (default: `10`; `0` = no limit)
 - `xbmc_user` - username to login to XBMC web interface (default: `None`)
 - `xbmc_pass` - password to login to XBMC web interface (default: `None`)
 - `bw_list` - black- or white-list users and commands (default: `[('w','*','*')]`)
 - `chat_ctrl` - set to `True` to enable `die` and `reboot` (default: `False`)
 - `ping_freq` - set to an integer to ping the server at that interval (default: `None`)
 - `private_domain` - set to `True` to only accept PMs from Sibyl's XMPP domain, or pass a string to specify a domain (default: `False`)
 - `res` - XMPP resources, default is the name of the class (i.e. `'SibylBot'`)

# <a name="fun-xbmc"></a>Function: xbmc

Builds a JSON-RPC request using the Python `requests` library and returns the response.

### Usage:

 - `result = xbmc(ip,method,params)`

### Required parameters:

 - `ip` - a string for the IP address of the web server to query in the form `'x.x.x.x'`
 - `method` - a string containing a valid XBMC JSON-RPC query

### Optional parameters:

 - `params` - a dict of additional parameters to send in the JSON-RPC call (default: `None`)
 - `user` - XBMC webserver username
 - `pword` - XBMC webserver password

### Returns:

 - `result` - the JSON-RPC response as a dict

# <a name="fun-xbmc_active_player"></a>Function: xbmc_active_player

Convenience method to get the id of the currently active player.

### Usage:

 - `pid = xbmc_active_player(ip)`

### Required parameters:

 - `ip` - a string for the IP address of the web server to query in the form `'x.x.x.x'`

### Optional parameters:

 - `user` - XBMC webserver username
 - `pword` - XBMC webserver password

### Returns:

 - `pid` - `0` for audio, `1` for video, `2` for picture, `None` if nothing playing

# <a name="fun-time2str"></a>Function: time2str

Convert a JSON-RPC time response from a dict to a str.

### Usage:

 - `s = time2str(t)`

### Required parameters:

 - `t` - a `Global.Time` of the form `{'hours':a,'minutes':b,'seconds':c,'milliseconds':d}`

### Returns:

 - `s` - a string of the form `mm:ss` or `hh:mm:ss`

# <a name="fun-rlistdir"></a>Function: rlistdir

List all sub-directories of the given local directory.

### Usage:

 - `dirs = rlistdir(path)`

### Required parameters:

 - `path` - a local directory to traverse

### Returns:

 - `dirs` - a list of all sub-directories found in `path`

# <a name="fun-rlistfiles"></a>Function: rlistfiles

List all files in all sub-directories of the given local directory.

### Usage:

 - `files = rlistfiles(path)`

### Required parameters:

 - `path` - a local directory to traverse

### Returns:

 - `files` - a list of all files in all sub-directories in `path`

# <a name="fun-rsambadir"></a>Function: rsambadir

List all sub-directories of the given samba directory.

### Usage:

 - `dirs = rsambadir(smb,path)`

### Required parameters:

 - `smb` - an `smbclient.SambaClient` instance
 - `path` - a samba directory to traverse (example: `'/'`)

### Returns:

 - `dirs` - a list of all sub-directories found in `path` (example: `'smb://THESCHWA/videos/blender.open.movie/'`)

# <a name="fun-rsambafiles"></a>Function: rsambafiles

List all files in all sub-directories of the given samba directory.

### Usage:

 - `files = rsambafiles(smb,path)`

### Required parameters:

 - `smb` - an `smbclient.SambaClient` instance
 - `path` - a samba directory to traverse (example: `'/'`)

### Returns:

 - `files` - a list of all files in all sub-directories in `path` (example: `'smb://THESCHWA/videos/blender.open.movie/big.buck.bunny.mp4'`)

# <a name="fun-checkall"></a>Function: checkall

Make sure that the list of names matches the given string.

### Usage:

 - `match = checkall(terms,s)`

### Required parameters:

 - `terms` - list of strings to check for in `s`
 - `s` - string to check against `terms`

### Returns:

 - `match` - `True` only if all strings in `terms` are found in `s` and all strings in `terms` starting with `-` are not found in `s`, ignoring case. Respects quote-blocking. Otherwise returns `False`.

# <a name="fun-list2str"></a>Function: list2str

Turn the given list into a string with each entry on a new line and always use `'`.

### Usage:

 - `s = list2str(l)`

### Required parameters:

 - `l` - list of strings

### Returns:

 - `s` - formatted string that looks better in most chat clients