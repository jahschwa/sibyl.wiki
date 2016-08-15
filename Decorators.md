In python, decorators are simply a short-hand for modifying functions. In
Sibyl, decorators are the basis for its config and plug-in frameworks. Upon
initialization, Sibyl searches the directory specified by the `cmd_dir` config
option (default `cmds/`) for `.py` files containing decorated functions. It
also searches in `protocols/` for `@botconf` only. All decorators can be
imported from `lib.decorators` for use in plug-ins. Below is a short listing
with brief descriptions. For detailed explanations and examples, click the
links or scroll down the page.

* [`botcmd`](#botcmd) - chat commands
* [`botfunc`](#botfunc) - helper functions
* [`botinit`](#botinit) - bot initialisation
* [`botdown`](#botdown) - bot shutdown
* [`botcon`](#botcon) - successfully connected to server
* [`botdiscon`](#botdiscon) - disconnected from server
* [`botrecon`](#botrecon) - attempting to reconnect to server
* [`botrooms`](#botrooms) - successfully joined a room
* [`botroomf`](#botroomf) - failed to join a room
* [`botstatus`](#botstatus) - received a STATUS update
* [`boterr`](#boterr) - received an `ERROR` message
* [`botmsg`](#botmsg) - received a `PRIVATE` or `GROUP` message
* [`botpriv`](#botpriv) - received a `PRIVATE` message
* [`botgroup`](#botgroup) - received a `GROUP` message
* [`botidle`](#botidle) - about once per second
* [`botconf`](#botconf) - add options to parse from the config file

## Detailed Decorator Explanations

### botcmd

This decorator makes the function available as a chat command using the name of
the function. You can also specify a different function name with the `name`
kwarg (defaults to the function name) and specify to hide the command from the
help listing with the `hidden` kwarg (defaults to `False`). Finally, you can
restrict chat commands with the `chat_ctrl` arg (defaults to `False`), which
will disable the command unless the user sets the config option `chat_ctrl` to
`True`. Below we define two chat commands, `foo` and `explode`, as well as some
other triggers necessary for the latter.

```
import time,random
from lib.decorators import botcmd,botinit,botidle

@botcmd
def foo(bot,mess,args):
  frm = mess.get_from().get_name()
  return 'Message from %s with args %s' % (frm,args)

@botcmd(name='explode',hidden=True,chat_ctrl=True)
def this_name_doesnt_matter(bot,mess,args):
  bot.explode_time = time.time()+random.randint(0,600)
  bot.fuse_lighter = mess.get_from().get_name()

@botinit
def init(bot):
  bot.add_var('explode_time')
  bot.add_var('fuse_lighter')
  random.seed(time.time())

@botidle
def check(bot):
  if not bot.explode_time:
    return
  if bot.explode_time<=time.time()
    bot.protocol.send('BOOM!',bot.fuse_lighter)
    bot.quit('Sibyl exploded')
```

Functions using `@botcmd` must accept 3 parameters as shown above. The `bot`
parameter is the `SibylBot` object itself. The `mess` parameter is a
`lib.protocol.Message` object. The `args` parameter is a list containing the
message text that invoked the command, but not including the command name
itself. If you return a string from the function, it will be sent as a reply to
the user who invoked the command. These functions must have unique names across
every plug-in. Duplicates will cause the bot to fail.

### botfunc

Adds the function as an attribute of the bot itself. This is useful for cases
where other plug-ins may want to use a function. Functions using `@botfunc` are
never used by the bot; they are only called by plug-ins.

```
from lib.decorators import botfunc

@botfunc
def reply(bot,text,mess):
  bot.protocol.send(text,mess.get_from())
```

The bot is always passed as the first parameter, but other than that functions
using `@botfunc` can define whatever additional parameters they like. These
functions must have unique names across all plug-ins. Duplicates will be
overwritten in no particular order.

### botinit

The function will be run during the initialisation of the bot. This is useful
for initialising variables or reading data files. These functions are run in
`__init__` inside `jabberbot.py`.

```
from lib.decorators import botinit

@botinit
def init(bot):
  bot.add_var('foo')
```

These functions must accept exactly 1 parameter, which is the bot itself. Also
note that `@botinit` functions are called after config values have already been
loaded. Init functions from multiple plug-ins are not guaranteed to execute in
a specific order.

### botdown

The function will run when the bot is restarting or shutting down. The bot is
already disconnected from the chat server at this point.

```
from lib.decorators import botdown

@botdown
def save_config(bot):
  bot.run_cmd('config',['save','*'])
```

These functions must accept exactly 1 parameter, which is the bot itself.
Multiple `@botdown` functions are not guaranteed to execute in a specific order.

### botcon

The function will run whenever the bot successfully connects to the chat
server. These run after successful authentication, so you can send messages or
do anything else.

```
import time
from lib.decorators import botinit,botcon,botcmd

@botinit
def init(bot):
  bot.add_var('last_connect')

@botcon
def connected(bot):
  bot.last_connect = time.time()

@botcmd
def uptime(bot,mess,args):
  return 'Connected since '+time.asctime(time.localtime(bot.last_connect))
```

These functions must accept exactly 1 parameter, which is the bot itself.

### botdiscon

The function will run whenever the bot is disconnected from the chat server.
This includes failing a reconnection attempt.

```
import time
from lib.decorators import botconf,botdiscon

@botconf
def conf(bot):
  return {'name':'discon_log',
          'default':'data/sibyl_discon.log',
          'valid':bot.conf.valid_file}

@botdiscon
def log(bot,e):
  with open(bot.opt('discon_log'),'a') as f:
    f.write('%s | %s\n' % (time.asctime(),e.__class__.__name__))
```

These functions must accept exactly 2 parameters. The first is the bot itself,
and the second is the exception raised by the disconnect. It can be any of:
`ConnectFailure`, `PingTimeout`, `ServerShutdown` which can be imported from
`lib.protocol`.

### botrecon

The function will run whenever the bot attempts to reconnect after having
disconnected. It runs just before we try to reconnect. Once the result of the
connection attempt is known, `@botcon` or `@botdiscon` will run as needed.

```
from lib.decorators import botinit,botrecon,botcmd

@botinit
def init(bot):
  bot.add_var('recon_attempts',0)

@botrecon
def count(bot):
  bot.recon_attempts += 1
  if bot.recon_attempts>5:
    bot.quit('Failed to reconnect after 5 attempts.')

@botcon
def reset(bot):
  bot.recon_attempts = 0
```

These functions must accept exactly 1 parameter, which is the bot itself.

### botrooms

The function is run upon successfully joining a room, whether at bot
initialisation, or when running a chat command.

```
from lib.decorators import botrooms

@botrooms
def announce(bot,room):

  bot.protocol.send('All systems operational.',room)
```

These functions must accept exactly 2 parameters. The first is the `bot` itself,
and the second is the `room` that was joined as a string.

### botroomf

Same as `@botrooms` except run when the bot fails to join a room. It also takes
a third parameter, `error`, which is a string describing the reason for failure.

```
from lib.decorators import botroomf

@botroomf
def room_fail(bot,room,error):

  bot.log.error('Failed to join room "%s" (%s)' % (room,error))
```

### botstatus

The function will be run upon receiving a message with type `Message.STATUS`.
Which should be whenever a user logs on, changes their status, or logs off.

```
from lib.decorators import botstatus
from lib.protocol import Message

@botstatus
def hello(bot,mess):
  if mess.get_status()[0]==Message.AVAILABLE:
    frm = mess.get_from()
    bot.protocol.send('Welcome back %s!' % frm.get_name(),frm)
```

They must accept exactly 2 parameters: `bot` is the bot itself and `mess` is a
`lib.protocol.Message` object. Note that `mess.get_status()` returns a tuple of
the form `(status,msg)` where `status` is any of: `Message.UNKNOWN`,
`Message.OFFLINE`, `Message.EXT_AWAY`, `Message.AWAY`, `Message.DND`,
`Message.AVAILABLE` and `msg` is the user's custom status text.

### boterr

The function will be run upon receiving a message with type `Message.ERROR`.
Doing anything significant with these is usually protocol specific.

```
from lib.decorators import boterr

@boterr
def log(bot,mess):
  bot.log.err('Received ERROR message: mess.get_text())
```

They must accept exactly 2 parameters: `bot` is the bot itself and `mess` is a
`lib.protocol.Message` object.

### botmsg

The function will be run upon receiving a message of type either
`Message.PRIVATE` or `Message.GROUP`. It is run before chat commands if the
message would invoke one.

```
from lib.decorators import botmsg

@botmsg
def replace(bot,mess,cmd):

  if 'emacs' in text.lower():
    bot.protocol.send('s/emacs/vi/',mess.get_from())
```

These functions must accept exactly 3 parameters: `bot` is the bot itself,
`mess` is a `lib.protocol.Message` object, and `cmd` is a list containing the
command name and args if one will be run. If the message isn't running a
command, then `cmd` will be `None`. Thus functions can decide not to execute if
the invoking message is running a chat command.

### botpriv

Just like `@botmsg` but only activates for `Message.PRIVATE` messages.

### botgroup

Just like `@botmsg` bot only activates for `Message.GROUP` messages.

### botidle

The function will be called in the bot's idle loop, or approximately once per
second (exact frequency not guaranteed). This can be used, for example, to set
an alarm by constantly checking the current time.

```
import time
from lib.decorators import botidle

@botidle
def chime(bot):
  t = time.localtime()
  if t.tm_min==0:
    return 'Ding! It's %i o'clock!' % t.tm_hour
```

The function must accept only one parameter, which is the bot itself. Functions
using `@botidle` should not take long to execute, or else the bot may become
slow to respond to messages.

### botconf

The function will return a list of config options that Sibyl will then look for
in the config file. These functions are called in `__init__` inside
`sibylbot.py`. The config values specified by functions using `@botconf` will
all be set to default or read from the config file before `@botinit` functions
are called.

```
from lib.decorators import botconf

def conf(bot):
  return [{'name':'foo','default':'bar'},
          {'name':'has_whales','default':False,'parse':bot.conf.parse_bool},
          {'name':'myopt','default':0,'valid':valid,'parse':parse}]

def valid(conf,val):
  if val<0:
    conf.log('warning','Option "myopt" must be positive')
    return False
  if val>10:
    conf.log('warning','Option "myopt" cannot exceed 10')
  return True

def parse(conf,opt,val):
  return float(val)
```

The function must accept exactly 1 parameter which is the bot itself. It must
return a list of dictionaries defining config options. Each dictionary must
have the keys `'name'` and `'default'`. Optionally they may also contain
`'parse'` and `'valid'`. For more explanation see the `Adding Config Options`
section above.
