# Command Syntax and Explanations
Basic help is avaiable with `sibyl help`. Optional arguments are listed inside `[]`. Note that prefacing commands with the bot's `NICKNAME` (default `sibyl`) is only necessary in a MUC.

### audio
`sibyl audio search1 [search2 search3 ...]`

Search `audio_dirs` and play the matching file. If there are multiple matches, a list of paths is returned. In such a case, execute the command again with additional search terms to select only a single file. Note that the search terms are matched to the entire file path, not just the file name itself. A file is considered a match if it contains all of the given search terms, ignoring case. You can exclude a term instead of including a term by prefacing it with `-` as in `-string`. Quote phrases with spaces in them are also supported as in `"two words"`.

### audios
`sibyl audios search1 [search2 search3 ...] [item#]`

As `audio` but searches for a directory and plays its contents. If the last parameter is an integer the player begins at that item, otherwise it begins at the first item. Note that shuffling may interfere with specifying an item number.

### bookmark
`sibyl bookmark [name]`

Saves your position and time in the current playlist and file. Only works after using the `audios` or `videos` commands to watch a directory-defined "playlist". If `name` is not supplied, the bookmark is named using the full path to the directory.

### bookmarks
`sibyl bookmarks [show|remove] [name]`

This command interfaces with the bookmark store. It has two different options with various effects:
 - `show` - prints a list of all saved bookmarks
 - `show name` - prints a list of bookmarks containing `name`
 - `remove name` - deletes any bookmarks containing `name`
 - `remove *` - deletes all bookmarks

### die
`sibyl die`

Kills sibyl using `sys.exit()`. Note that this does not clean up the PID file created by the init script. This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

### echo
`sibyl echo text`

Sibyl responds with the entered `text`.

### fullscreen
`sibyl fullscreen`

Toggles the fullscreen GUI.

### hello
`sibyl hello`

Simple test to make sure the bot is working. Sibyl responds with `Hello World!`.

### help
`sibyl help`

Print short help text for every command.

### hop
`sibyl hop [small|big] [back|forward]`

Hop forward or backward based on XBMC's configured hop distances. The defaults are `small` and `back`, so calling `sibyl hop` is the same as `sibyl hop small back`.

### info
`sibyl info`

Responds with info about the currently playing file. Includes type, current time, and file name.

### jump
`sibyl jump [item#]`

Jump to the specified item number in the playlist.

### library
`sibyl library [info|load|rebuild|save]`

Sibyl maintains a list of files and folders to speed up searching referred to as its "library". You can use this function to interact with it. The library is saved using python's `pickle` module.

 - `info` - Respond with the last time the library was updated
 - `load` - Reload the library from the pickle file (default: `sibyl.pickle`)
 - `rebuild` - Traverse all search directories, build the library, then save it
 - `save` - Save the library to a pickle file (default: `sibyl.pickle`)

### logging
`sibyl logging [critical|error|warning|info|debug|clear]`

All options except the last set the logging level (default: `warning`). See python's `logging` module for more details. This can be useful for debugging without having to restart the bot. The `clear` option clears the log file.

### network
`sibyl network`

Responds with some basic network info. Could be helpful if you have dynamic DNS or a dynamic external IP address. The returned addresses are explained below:
 - `My IP` - the device running Sibyl
 - `RPi IP` - passed during bot instantiation as `RPI_IP`
 - `External IP` - seen by the internet (uses `http://ipecho.net/plain`)

### next
`sibyl next`

Play the next file in the playlist.

### pause
`sibyl pause`

Pause the currently playing file.

### play
`sibyl play`

Resume playing the current file.

### prev
`sibyl prev`

Play the previous file in the playlist. _Implementation note_: this command actually calls the XBMC `Previous` function twice since the first call just goes to the beginning of the file.

### random
`sibyl random [search1 search2 ...]`

Play a random audio file. If `search` is provided, the random file is chosen from among those whose path contains `search`. This command recognizes `-` and quotes as others do.

### reboot
`sibyl reboot`

Reboot the bot using the init script. Specifically calls `service sibyl restart`. This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

### restart
`sibyl restart`

Go back to the beginning of the current file (i.e. seek to 0:00).

### resume
`sibyl resume [name] [next]`

Resume playing from the location denoted in a bookmark. Its behavior is as follows:
 - `resume` - start playing from the most recently added bookmark
 - `resume name` - start playing from the bookmark that matches name
 - `resume [name] next` - as above, but start at the beginning of the next playlist item

### search
`sibyl search search1 [search2 search3 ...]`

Same as `audio` but searches both `audio_dirs` and `video_dirs` for matching files and folders. This command does not interact with XBMC.

### seek
`sibyl seek [hh:m]m:ss`

Seek to the given time in the current file.

### stop
`sibyl stop`

Stop playing the current file.

### stream
`sibyl stream URL`

Open the given URL using a video Add-On. You must have the relevant XBMC addon installed. Supported streams:
 - YouTube
 - Twitch TV Live

### tv
`sibyl tv [command]`

Send a command to `cec-client` to control a TV attached by HDMI. You can get a list of commands by entering `echo help | cec-client` on the command line. I have only tested `on`, `standby`, and `as`.

### ups
`sibyl ups tracking#`

Return the most recent activity from the UPS website for the indicated tracking number.

### video
`sibyl video search1 [search2 search3 ...]`

Same as `audio` but uses `video_dirs` to search.

### videos
`sibyl videos search1 [search2 search3 ...] [item#]`

Same as `audios` but uses `video_dirs` to search.

### wiki
`sibyl wiki topic`

Returns a link and brief from Wikipedia based on the search results for `topic`. YMMV.