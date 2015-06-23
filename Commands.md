# Command Syntax and Explanations
Basic help is avaiable with `sibyl help`. Optional arguments are listed inside `[]`.

### audio
`sibyl audio search1 [search2 search3 ...]`

Search `AUDIODIRS` and play the matching file. If there are multiple matches, a list of paths is returned. Execute the command again with additional search terms to select only a single file. Note that the search terms are matched to the entire file path, not just the file name itself. A file is considered a match if it contains all of the given search terms, ignoring case. You can exclude a term instead of including a term by prefacing it with `-` as in `-string`. 

### audios
`sibyl audios search1 [search2 search3 ...] [item#]`

As `audio` but searches for a directory and plays its contents. If the last parameter is an integer (i.e. valid parameter for python's `int()` function) the player begins at that item, otherwise it begins at the first item.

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

Jump to the specified item in the playlist.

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

Play the previous file in the playlist. Note that this command actually calls the XBMC Previous function twice since the first call just goes to the beginning of the file.

### restart
`sibyl restart`

Go back to the beginning of the current file.

### seek
`sibyl seek [hh:m]m:ss`

Seek to the given time in the current file. Note that hours are optional.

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

Send a command to `cec-client` to control a TV attached by HDMI. You can get a list of commands by entering `echo help | cec-client` on the command line. Personally I mostly use `on` and `standby`.

### video
`sibyl video search1 [search2 search3 ...]`

Same as `audio` but uses `VIDEODIRS` to search.

### videos
`sibyl videos search1 [search2 search3 ...] [item#]`

Same as `audios` but uses `VIDEODIRS` to search.