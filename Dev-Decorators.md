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
help listing with the `hidden` kwarg (defaults to `False`). You can restrict
chat commands with the `chat_ctrl` kwarg (defaults to `False`), which will
disable the command unless the user sets the config option `chat_ctrl` to
`True`. Finally, you can run the command in its own thread by setting
`thread=True`. Below we define two chat commands, `foo` and `explode`, as well
as some other triggers necessary for the latter.

```
import time,random
from lib.decorators import botcmd,botinit,botidle

@botcmd
def foo(bot,mess,args):
  frm = mess.get_from().get_name()
  return 'Message from %s with args %s' % (frm,args)

@botcmd(name='explode',hidden=True,ctrl=True)
def this_name_doesnt_matter(bot,mess,args):
  bot.explode_time = time.time()+random.randint(0,600)
  bot.fuse_lighter = mess.get_from()

@botinit
def init(bot):
  bot.add_var('explode_time')
  bot.add_var('fuse_lighter')
  random.seed(time.time())

@botidle
def check(bot):
  if not bot.explode_time:
    return
  if bot.explode_time<=time.time():
    bot.send('BOOM!',bot.fuse_lighter)
    bot.quit('Sibyl exploded')
```

Functions using `@botcmd` must accept 3 parameters as shown above. The `bot`
parameter is the `SibylBot` object itself. The `mess` parameter is a
`lib.protocol.Message` object. The `args` parameter is a list containing the
message text that invoked the command, but not including the command name
itself. If you return a string from the function, it will be sent as a reply to
the user who invoked the command. These functions must have unique names across
every plug-in. Duplicates will cause the bot to fail.

Be aware that, by default, chat commands are synchronous, and so the bot won't
process other chat commands or hooks until it has finished executing the
current command. If your command takes a long time to run, you should consider
running it in a thread with `thread=True`. Please read the Threading section at
the bottom of the page.

Finally, if you pass the `name` kwarg to the decorator, it must consist only of
alphanumeric characters and underline [a-z][0-9][_]. Also note that sibyl
ignores case in chat command names.

### botfunc

Adds the function as an attribute of the bot itself. This is useful for cases
where other plug-ins may want to use a function. Functions using `@botfunc` are
never used by the bot; they are only called by plug-ins.

```
from lib.decorators import botfunc

@botfunc
def reply(bot,text,mess):
  bot.send(text,mess.get_from())
```

The bot is always passed as the first parameter, but other than that functions
using `@botfunc` can define whatever additional parameters they like. These
functions must have unique names across all plug-ins. Duplicates will be
overwritten in no particular order.

### botinit

The function will be run during the initialisation of the bot. This is useful
for initialising variables or reading data files. These functions are run in
`__init__` inside `sibylbot.py`.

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
  bot.add_var('last_connect',{})

@botcon
def connected(bot,proto):
  bot.last_connect[proto] = time.time()

@botcmd
def uptime(bot,mess,args):
  t = time.asctime(time.localtime(bot.last_connect[proto]))
  return 'Connected since '+t
```

These functions must accept 2 parameters. The first is the bot itself and the
second is the name of the protocol that connected.

### botdiscon

The function will run whenever the bot is disconnected from the chat server.
This includes failing a reconnection attempt. We'll call the below example
`discon.py` for purposes of config names.

```
import time
from lib.decorators import botconf,botdiscon

@botconf
def conf(bot):
  return {'name':'file',
          'default':'data/sibyl_discon.log',
          'valid':bot.conf.valid_file}

@botdiscon
def log(bot,proto,e):
  with open(bot.opt('discon.file'),'a') as f:
    f.write('%s | %s\n' % (time.asctime(),e.__class__.__name__))
```

These functions must accept exactly 3 parameters. The first is the bot itself,
the second is the name of the protocol that disconnected, and the third is the
exception raised by the disconnect. It can be any of: `ConnectFailure`,
`PingTimeout`, `ServerShutdown` which can be imported from `lib.protocol`.

### botrecon

The function will run whenever the bot attempts to reconnect after having
disconnected. It runs just before we try to reconnect. Once the result of the
connection attempt is known, `@botcon` or `@botdiscon` will run as needed.

```
from lib.decorators import botinit,botrecon,botcmd

@botinit
def init(bot):
  bot.add_var('recon_attempts',{})

@botrecon
def count(bot,proto):
  bot.recon_attempts[proto] += 1
  if bot.recon_attempts[proto]>5:
    bot.quit('Protocol %s failed to reconnect after 5 attempts.' % proto)

@botcon
def reset(bot,proto):
  bot.recon_attempts[proto] = 0
```

These functions must accept 2 parameters. The first is the bot itself and the
second is the name of the protocol that is attempting to reconnect.

### botrooms

The function is run upon successfully joining a room, whether at bot
initialisation, or when running a chat command.

```
from lib.decorators import botrooms

@botrooms
def announce(bot,room):

  bot.send('All systems operational.',room)
```

These functions must accept exactly 2 parameters. The first is the `bot` itself,
and the second is the `lib.protocol.Room` object that was joined.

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
    bot.send('Welcome back %s!' % frm.get_name(),frm)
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

  if 'emacs' in mess.get_text().lower():
    bot.send('s/emacs/vi/',mess.get_from())
```

These functions must accept exactly 3 parameters: `bot` is the bot itself,
`mess` is a `lib.protocol.Message` object, and `cmd` is a list containing the
command name and args if one will be run (e.g.
`['bookmark','set','bob-southpark]`). If the message isn't running a command,
then `cmd` will be `None`. Thus functions can decide not to execute if the
invoking message is running a chat command.

### botpriv

Just like `@botmsg` but only activates for `Message.PRIVATE` messages.

### botgroup

Just like `@botmsg` bot only activates for `Message.GROUP` messages.

### botidle

The function will be called in the bot's idle loop, or approximately once per
second (exact frequency not guaranteed). This can be used, for example, to set
an alarm by constantly checking the current time. You can specify a frequency
for execution with the `freq` kwarg, although this can never be lower than the
`idle_freq` config option. Finally, the hook will run in its own thread if you
set the `thread` kwarg to `True`.

```
import time
from lib.decorators import botinit,botidle

@botinit
def init(bot):
  bot.add_var('last_chime')

@botidle
def chime(bot):
  t = time.localtime()
  if t.tm_hour==bot.last_chime:
    return
  if t.tm_min==0:
    bot.last_chime = t.tm_hour
    for proto in bot.protocols:
      for room in proto.get_rooms(in_only=True):
        proto.send("Ding! It's %i o'clock!" % t.tm_hour,room)
```

The function must accept only one parameter, which is the bot itself. Functions
using `@botidle` should not take long to execute, or else the bot may become
slow to respond to messages.

Sibyl times botidle hooks to make certain they aren't taking a long time. There
is an internal counter for each `@botidle` hook. If a hook takes longer than
the `idle_time` config option, sibyl increments its counter. If the hook
finishes within the limit, the counter is instead decremented (minimum 0). Once
the counter for a given hook reaches the `idle_count` config option, the hook
will be deleted. In this way, only hooks that consistently exceed the time limit
will be disabled.

In general @botidle hooks should only take a fraction of a second to execute;
otherwise the bot may become slow to respond. If you have a hook that takes
longer than a second, you should consider running it in its own thread by
setting `thread=True`. Please read the Threading section at the bottom of this
page.


### botconf

The function will return a list of config options that Sibyl will then look for
in the config file. These functions are called in `__init__` inside
`sibylbot.py`. The config values specified by functions using `@botconf` will
all be set to default or read from the config file before `@botinit` functions
are called.

```
from lib.decorators import botconf

@botconf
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
    return False
  return True

def parse(conf,opt,val):
  return float(val)
```

The function must accept exactly 1 parameter which is the bot itself. It must
return a list of dictionaries defining config options. Each dictionary must
have the key `'name'`. Optionally they may also contain `'default'`, `'req'`,
`'parse'`, `'valid'`, and `'post'`. For more explanation see [the config
section on the Plug-Ins page][plug].

## Threading

Although both `@botcmd` and `@botidle` have a `thread` option, it is still up
to you, the developer, to ensure thread-safety. Read and write operations by
themselves are mostly thread safe. However, reading and then writing is usually
not. For example let's say your plugin has an integer variable `num`:

```
# Initialization example
@botinit
def init(bot):
  bot.add_var(num,0)

# Chat command example
@botcmd(thread=True)
def example(bot,mess,args):

  # Thread-safe read followed by logic depending on the value of x
  # x = bot.num

  # Thread-safe write
  # bot.num = 5

  # Not thread-safe
  bot.num += 1
```

In the last example with `+=` we could also write it as `bot.num = bot.num+1`.
This is a problem, because it's possible another thread could change the value
of `bot.num` in between the read (right side of equals) and write (left side).
Here's a quick step-by-step of how this could happen:

```
 1) A user calls the example command in chat
 2) Sibyl spawns a new thread (we'll call it T1) and runs the command in it
 3) T1 reaches "bot.num += 1"
 4) T1 reads the value of bot.num and gets 3
 5) Another user calls the example command in chat, interrupting T1
 6) Sibyl spawns a new thread T2 and runs the command in it
 7) T2 reaches "bot.num += 1"
 8) T2 reads the value of bot.num and gets 3
 9) T2 adds 1 and stores bot.num to be 4
10) T2 exits
11) T1 resumes where it left off
12) T1 still has its old value for bot.num which is 3
13) T1 adds 1 and stores bot.num to be 4
14) T1 exits
```

The end result is that, even though we started with `3` and incremented twice
with `bot.num += 1`, the final value isn't `5` as might be expected. Instead,
in this particular instances, it's `4`. It is your job to make certain things
like this don't happen. What makes this annoying to debug is that the behavior
will be inconsistent; sometimes the end value will be `4` and sometimes it will
be `5`. For this purpose, you can use python's `threading.Lock`,
`threading.Event`, and `Queue.Queue` classes. For an example of these, you can
look at the `library` command from the plugin of the same name.

### Built-in Commands

The following commands and objects in `SibylBot` are guaranteed thread-safe:

 - `del_hook`
 - `get_protocol`
 - `has_plugin`
 - `log`
 - `opt`
 - `quit`
 - `reboot`
 - `send`

The following are not guaranteed thread-safe in every situtation, but might
still be usable in a thread if you know what you're doing:

 - `conf`
 - `run_cmd`

 [plug]: https://github.com/TheSchwa/sibyl/wiki/Dev-Plug-Ins#adding-config-options
