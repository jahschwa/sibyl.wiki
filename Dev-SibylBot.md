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
add_var(name,val,persist)                       # add an instance variable to the bot instance
del_cmd(name)                                   # delete a chat command
del_hook(func,dec)                              # delete a hook by passing a reference to the function
error(msg,ns)                                   # add an error tracked by the "errors" chat cmd
get_protocol(name)                              # return the Protocol object with the given name
has_plugin(name)                                # return True if the given name is loaded else False
log_ex(ex,short_msg,long_msg)                   # log and exception and its traceback
match_bw(mess,cmd_name)                         # return the applicable bw_list rule
opt(name)                                       # return the value of the given config option name
quit(msg)                                       # cleanly shutdown the bot and log msg
reboot(msg)                                     # cleanly reboot the bot and log msg
register_cmd(func,ns,name,ctrl,hidden,thread)   # register a new chat command
reply(text,mess,broadcast,frm,users,hook,emote) # reply to the specified Message
run_cmd(cmd,args,mess,check_bw)                 # run the specified command passing args and mess
run_forever()                                   # connect and handle messages return reboot=True/False
send(text,to,broadcast,frm,users,hook,emote)    # send text to the specified User or Room
set_idle_freq(func,freq)                        # set the frequency for an @botidle hook
which(name)                                     # return which plugin has the specified cmd (or None)
```

### Persistent Storage

You can use persistent storage by passing `persist=True` to the `add_var()`
method. Such variables will be saved and loaded from a `pickle` file on bot
shutdown and startup. Only pickleable objects can be stored persistently. This
includes primitives like `str` and `int`, as well as `Collections` like `list`
and `dict` that contain primitives. If in doubt, you can test whether an object
is pickleable as shown below. If the object isn't pickleable it will raise an
exception.

```
import pickle

with open('temp.pickle','wb') as f:
  pickle.dump(myobject)
```

**IMPORTANT:** Persistent storage may not work correctly with `Message`, `User`, and `Room` objects

The `Message`, `User`, and `Room` objects are handled differently in persistent
storage. When saving them their references to their protocol objects are
replaced with `str` names of their protocols because most `Protocol` objects
are not pickleable. During bot startup, Sibyl iterates recursively over every
`Collection` in its persistent storage and restores their protocol variables to
be actual `Protocol` objects. So if you store a list of `Message` objects,
everything will work out fine. If you store a custom object (e.g. `Roster`)
that has an instance variable containing a list of `Message` objects (e.g.
`Roster.msgs`) then they will not be automatically restored and will not work
correctly with Sibyl. Additionally, if you store a `Message` from the `xmpp`
protocol, and the user restarts the bot after disabling that protocol,
restoring that object will also fail and likely lead to unexpected behavior
later in execution. If you account for everything you can still pickle these
objects, but in general I would just avoid doing so altogether.

## Config Object

Sibyl's `sibyl.lib.config.Config` object can be accessed with the `conf` field
(e.g. `bot.conf`). For more details see the [Config Object page][conf].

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
about   # reply with some relevant info
errors  # list errors encountered during startup
git     # send a link to the github page
hello   # say "Hello World!" in reply
help    # list available commands
last    # reply with the last command the invoking user executed
redo    # execute the last command again
stats   # respond with some usage statistics
uptime  # respond with how long the bot has been alive
```

 [conf]: https://github.com/TheSchwa/sibyl/wiki/Dev-Config
 [cmds]: https://github.com/TheSchwa/sibyl/wiki/Commands
