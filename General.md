The `general` plug-in contains commands that don't fit in others. This includes
commands to control the bot itself, as well as a few others.

## Commands

* `config`: view and edit config - config (show|set|save|diff|reset) (opt|*) [value]
* `die`: kill sibyl
* `echo`: echo some text
* `log`: set the log level - log (critical|error|warning|info|debug|clear)
* `network`: reply with some network info
* `reboot`: restart sibyl
* `ups`: get latest UPS tracking status - sibyl ups number
* `wiki`: return a link and brief from wikipedia - wiki title

### config
`sibyl (show|set|save|diff|reset) (opt|*) [value]`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

Manages config options. This is a powerful command, and should almost always be
blacklisted for everyone else. Note that `username` and `password` cannot be
modified with this command.

 - `show *` - returns a list of all config options (`password` is redacted)
 - `show opt` - returns the value of the specified `opt`
 - `set opt value` - set `opt` to be `value` (not saved to the config file)
 - `save opt value` - save `opt` to be `value` (is saved in the config file)
 - `save *` - save all options that have been modified with `set` to the config file
 - `diff *` - lists all options that have been `set` but not `save`d
 - `diff opt` - displays the current and previous value of `opt`
 - `reset *` - resets all options that were changed via `set`
 - `reset opt` - resets the specified option to before it was changed via `set`

Please note that `diff` and `reset` do not work on options changed with `save`.

### die
`sibyl die`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

Kills sibyl using `sys.exit()`. Note that this does not clean up the PID file
created by the init script.

### echo
`sibyl echo text`

Sibyl responds with the entered `text`.

### log
`sibyl logging [critical|error|warning|info|debug|clear]`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

All options except the last set the logging level (default: `warning`). See
python's `logging` module for more details. This can be useful for debugging
without having to restart the bot. The `clear` option clears the log file.

### network
`sibyl network`

Responds with some basic network info. Could be helpful if you have dynamic DNS
or a dynamic external IP address. The returned addresses are explained below:

 - `My IP` - the device running Sibyl
 - `XBMC IP` - the `xbmc_ip` option set in the config file
 - `External IP` - seen by the internet (uses `http://ipecho.net/plain`)

### reboot
`sibyl reboot`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

Reboot the bot from within python. Depends on logic in `run.py` to work.

### ups
`sibyl ups tracking#`

Return the most recent activity from the UPS website for the indicated tracking
number.

### wiki
`sibyl wiki topic`

Returns a link and brief from Wikipedia based on the search results for
`topic`. The Wikipedia Open Search interface isn't always that nice, so YMMV.
