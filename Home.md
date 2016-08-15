Welcome to the sibyl wiki! Sibyl is a chat bot written in Python originally
intended for controlling XBMC/Kodi/OSMC. It is extensible via plug-ins for both
chat protocols and chat commands. It was inspired by the popular [hubot][hubot],
based on [JabberBot][jab], and it's namesake is a computer from the anime
Psycho-Pass. Please use the links to the right to browse the wiki!

### Setup

For detailed setup instructions, see the `Setup` section of the [README][read].
Currently Sibyl has only been tested on Linux, should run on Mac, and might not
work on Windows. To run as a daemon, you can use the example `init` or
`systemd` files. To run the script in a terminal, all you have to do is
`python run.py` or specify a different config file

### Getting Started

In order to get sibyl's attention in a room, you have to start your message with
sibyl's nickname (default `Sibyl`) or a command prefix (set with `cmd_prefix`).
In private chat those are unnecessary. If you ever need to pass a single option
to a chat command that contains spaces, you can enclose it in double quotes. Try
these commands out to start. For detailed info on chat commands see the
individual plug-in articles on this wiki.

- `hello`
- `about`
- `help`

### Config Options

You can find explanations of most config options in `sibyl.conf.default`. For
black- and white-listing users, visit [this page][bw]. Chat protocols may have
their own config options, which are explained on their wiki pages.

### Contact

Most general questions should be answered on the wiki. Bug reports should be
done using this project's issue tracker. Otherwise try the following:

- IRC - `#sibyl` at `irc.freenode.net`
- XMPP - `sibyl@conference.jahschwa.com`
- email - `haas.josh.a@gmail.com`

### Developers

Sibyl is written in Python, specifically Python 2, although that may change in
the future. See [Protocols][proto] and [Plug-Ins][plug] for more information on
extending Sibyl. To contribute please fork and create a pull request. What
follows is a brief outline of the files and directories:

- `cmds/` - contains Python scripts with chat commands
  - `cmds/custom/` - (not tracked by git) contains user-defined chat commands
- `data/` - default directory for files including log, library, etc.
- `lib/` - python files that make sibyl work
  - `lib/config.py` - config file parsing and management
  - `lib/decorators.py` - decorators for chat commands, config, and hooks
  - `lib/protocol.py` - base classes for chat protocols
  - `lib/util.py` - general functions that don't fit anywhere else
- `protocols/` - chat protocol plug-ins
- `tests/` - very basic unit tests (currently un-maintained)
- `CHANGELOG.md` - project changelog
- `LICENSE` - copy of the GPLv3
- `TODO.txt` - TODO tracking for developers
- `installdeps.sh` - installs dependencies
- `run.py` - run the bot e.g. `python run.py`
- `sibyl.conf.defauly` - default config file for users to edit
- `sibyl.init` - example `init` script
- `sibyl.sh` - wrapper to fork the process (used in the init script)
- `sibylbot.py` - main script containing the SibylBot class

[hubot]: https://github.com/github/hubot
[jab]: https://sourceforge.net/projects/pythonjabberbot/
[read]: https://github.com/TheSchwa/sibyl/blob/master/README.md
[proto]: https://github.com/TheSchwa/sibyl/wiki/Protocols
[plug]: https://github.com/TheSchwa/sibyl/wiki/Plug-Ins
[bw]: https://github.com/TheSchwa/sibyl/wiki/BW-List
