The main code for Sibyl is the `SibylBot` class in `lib/sibylbot.py`. Here
we'll talk about the user-facing functions and dev functions exposed by
`SibylBot`.

## Creating and Running

Most users should simply run the bot using `python run.py`, but running the bot
manually is quite simple. Creating a new `SibylBot` takes only a single
argument `conf_file` which is the path to the config file (defaults to
`'sibyl.conf'`). Running the bot just uses the `run_forever()` method. Note that
the `run_forever()` method returns `True` if the bot wants to reboot and `False`
otherwise. This is handled in `run.py` using `os.execv`. Note that just creating
a new bot instance as shown below will not redo imports which can cause problems
when editing/adding plug-ins.

```
from lib.sibylbot import SibylBot

reboot = True
while reboot:
  bot = SibylBot()
  reboot = bot.run_forever()
```

## Methods

These will commonly be used by plug-ins. For signatures see `lib/sibylbot.py`.

```
add_var(name,val,persist) # add an instance variable to the bot instance
del_hook(func,dec)        # delete a hook by passing a reference to the function
get_protocol(obj)         # return the bot's associated Protocol instance
has_plugin(name)          # return True if the given name is loaded else False
opt(name)                 # return the value of the given config option name
quit(msg)                 # cleanly shutdown the bot and log msg
reboot(msg)               # cleanly reboot the bot and log msg
run_cmd(name,args,mess)   # run the specified command passing args and mess
run_forever()             # connect and handle messages return reboot=True/False
send(text,to)             # send text to the specified User or Room
```

## Instance Vars

These will also commonly be used by plug-ins.

```
log                       # logging object similar to python's logging.Logger
conf                      # Config object (see lib/config.py)
```

## Protocol Callbacks

These are used by protocols to tell sibyl to process events.

```
bot._cb_message(mess)                   # process a Message
bot._cb_join_room_success(room)         # run hooks for joining a room
bot._cb_join_room_failure(room,error)   # run hooks for failing to join a room
```

## Chat Commands

Some built-in chat commands are included in `lib/sibylbot.py` and are listed
below. For more details visit [Commands][cmds].

```
redo    # execute the last command again
last    # reply with the last command the invoking user executed
git     # send a link to the github page
about   # reply with some relevant info
hello   # say "Hello World!" in reply
help    # list available commands
errors  # list errors encountered during startup
```

 [cmds]: https://github.com/TheSchwa/sibyl/wiki/Commands
