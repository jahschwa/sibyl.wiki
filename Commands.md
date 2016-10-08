The main purpose of sibyl is to do cool and useful things in a chat room.
Basic help is avaiable with `sibyl help`. Optional arguments are listed inside
`[]`. When an argument must be selected from a set number of choices, they are
listed as `(one|two|three...)`. Note that prefacing commands with the bot's
nick name (default `sibyl`) or the command prefix (default none) is only
necessary in a room. Normally spaces are used to separate arguments to a
command, but sibyl does support quote blocking. The commands explained on this
page are built-in to sibyl, not in a plug-in, and so are always available.
Some commands are restricted by the `chat_ctrl` config option and can only be
used if you set it to `True` (default `False`).

## Plug-Ins

Most commands in Sibyl exist as plug-in scripts. For info about individual
commands, refer to the pages below:

 - [Bookmark](https://github.com/TheSchwa/sibyl/wiki/Bookmark) - keep track of where you are in TV shows or podcasts
 - [General](https://github.com/TheSchwa/sibyl/wiki/General) - miscellaneous useful commands
 - [Library](https://github.com/TheSchwa/sibyl/wiki/Library) - search and play files from local or samba sources
 - [Note](https://github.com/TheSchwa/sibyl/wiki/Note) - create notes about anything
 - [Room](https://github.com/TheSchwa/sibyl/wiki/Room) - join/leave rooms and other commands
 - [XBMC](https://github.com/TheSchwa/sibyl/wiki/XBMC) - control an XBMC/Kodi/OSMC instance

### Adding New Plug-Ins

All you have to do is copy the plug-in `.py` file to your command directory. If
you don't know where that is, find where you downloaded sibyl and it will be
called `cmds`. If you're planning to do any work with sibyl and git, consider
placing the files in `cmds/custom`. If you have it enabled, you can use the
`reboot` chat command to load the new plug-ins. Otherwise you'll have to restart
Sibyl to use them.

### Disabling Plug-Ins

This is done using the config file in one of two ways. First, you can use the
`disable` config option to specify plug-ins you don't want Sibyl to load. For
example:

```
disable = bookmark,library,xbmc
```

You can also use the `enable` config option to specify which to plug-in you
want loaded. If you only have the 6 built-in plug-ins, then the below is
equivalent to above:

```
enable = general,note,room
```

You really shouldn't use both options at the same time, but if you do they will
both take effect, meaning a plug-in will only be loaded if it is in `enable` and
not in `disable`.


## Commands

* `about`: list version and loaded plugins
* `git`: return a link to the github page
* `hello`: reply if someone says hello
* `help`: respond with help info - help [command]
* `redo`: execute the last command again
* `last`: respond with the text of the last command that was executed
* `errors`: list errors encountered on bot startup

---

### about
`sibyl about`

Respond with version and plug-in info.

---

### git
`sibyl git`

Returns a link to the github project page.

---

### hello
`sibyl hello`

Simple test to make sure the bot is working. Sibyl responds with `Hello World!`.

---

### help
`sibyl help [command]`

If no arguments are passed, print short help text for every command. Otherwise
print the help text only for `command`.

---

### redo
`sibyl redo`

Execute the last command again (i.e. the most recent command that was not
`redo`). Can be called multiple times in succession. Every user's last command
is tracked separately.

---

### last
`sibyl last`

Respond with the last command the user executed.

---

### errors
`sibyl errors`

List any errors encountered during bot startup. This will mostly include
non-fatal config file errors.
