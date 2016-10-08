The `general` plug-in contains commands that don't fit in others. This includes
commands to control the bot itself, as well as a few others.

## Dependencies

* [cec-client][cec] - (OPTIONAL) HDMI CEC client for tv commands

## Config

* `general.config_rooms` - allow the `config` command in rooms (default `True`)

Not all devices are CEC capable, although the Raspberry Pi notably is. This
feature has only been tested on Linux. In order for the TV command to work
correctly, `cec-client` must be available on sibyl's user's PATH, and sibyl's
user must have access to the cec-adapater (e.g. `vchiq`) which can usually be
achieved by adding sibyl's user to the `video` group.

## Commands

* [`config`](#config): view and edit config - config (show|set|save|diff|reset) (opt|*) [value]
* [`die`](#die): kill sibyl
* [`echo`](#echo): echo some text
* [`log`](#log): set the log level - log (critical|error|warning|info|debug|clear)
* [`network`](#network): reply with some network info
* [`reboot`](#reboot): restart sibyl
* ['tv'](#tv): pass command to cec-client - tv (on|standby|as)
* [`ups`](#ups): get latest UPS tracking status - sibyl ups number
* [`wiki`](#wiki): return a link and brief from wikipedia - wiki title

---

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

---

### die
`sibyl die`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

Kills sibyl using `sys.exit()`. Note that this does not clean up the PID file
created by the init script.

---

### echo
`sibyl echo text`

Sibyl responds with the entered `text`.

---

### log
`sibyl logging [critical|error|warning|info|debug|clear]`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

All options except the last set the logging level (default: `warning`). See
python's `logging` module for more details. This can be useful for debugging
without having to restart the bot. The `clear` option clears the log file.

---

### network
`sibyl network`

Responds with some basic network info. Could be helpful if you have dynamic DNS
or a dynamic external IP address. The returned addresses are explained below:

 - `My IP` - the device running Sibyl
 - `XBMC IP` - the `xbmc_ip` option set in the config file
 - `External IP` - seen by the internet (uses `http://ipecho.net/plain`)

---

### reboot
`sibyl reboot`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

Reboot the bot from within python. Depends on logic in `run.py` to work.

---

### tv
`sibyl tv (on|standby|as)`

Can be used to control a connected HDMI television (does not work with all TVs).
You can turn it on or off with `on` and `standby`. You can also switch the TV
input to the HDMI connected to sibyl with `as`.

Please see the Dependencies section at the top of the page for additional info.

---

### ups
`sibyl ups tracking#`

Return the most recent activity from the UPS website for the indicated tracking
number.

---

### wiki
`sibyl wiki topic`

Returns a link and brief from Wikipedia based on the search results for
`topic`. The Wikipedia Open Search interface isn't always that nice, so YMMV.

 [cec]: http://libcec.pulse-eight.com/
