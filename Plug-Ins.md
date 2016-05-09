Most commands in Sibyl exist as plug-in python scripts. For info about those commands, refer to the individual plug-in pages below:

 - [Bookmark](https://github.com/TheSchwa/sibyl/wiki/Bookmark)
 - [General](https://github.com/TheSchwa/sibyl/wiki/General)
 - [Library](https://github.com/TheSchwa/sibyl/wiki/Library)
 - [MUC](https://github.com/TheSchwa/sibyl/wiki/MUC)
 - [Note](https://github.com/TheSchwa/sibyl/wiki/Note)
 - [XBMC](https://github.com/TheSchwa/sibyl/wiki/XBMC)

# Writing a Plug-In

Sibyl plug-ins are simple python scripts. Their filename must end in `.py` in order for Sibyl to load them. Plug-in files can contain anything, such as extra helper functions. But only functions using one of Sibyl's decorators will be loaded by Sibyl. The file `jabberbot.py` contains most of the decorators, namely `botcmd`, `botfunc`, `botinit`, `botmucs`, `botmucf`, `botmsg`, `botpres`, and `botidle`. The file `sibylbot.py` contains the last decorator, `botconf`. To use the decorators you must import them from their respective files. Function names are local to individual plug-ins unless otherwise noted in the decorate description. For every decorator except `botfunc` and `botconf` functions are stored in a dictionary and not as actual member variables of the bot.

## botcmd

This decorator makes the function available as a chat command using the name of the function. You can also specify a different function name with the `name` kwarg and specify to hide the command from the help listing with the `hidden` kwarg. The bot runs these functions inside `callback_message` in `jabberbot.py`.

```
from sibyl.jabberbot import botcmd

@botcmd
def foo(bot,mess,args):
  frm = str(mess.getFrom())
  args = args.split(' ')
  return 'Message from %s with args %s' % (frm,args)
```

Functions using `@botcmd` must accept 3 parameters as shown above. The `bot` parameter is the `SibylBot` object itself. The `mess` parameter is an [XMPPpy Message object](http://xmpppy.sourceforge.net/apidocs/xmpp.protocol.Message-class.html). The `args` parameter is a string containing the message text that invoked the command, but not including the command name itself. If you return a string from the function, it will be sent as a reply to the user who invoked the command. These functions must have unique names across every plug-in. Duplicates will be overwritten in no particular order.

## botfunc

Adds the function as an attribute of the bot itself. This is useful for cases where other plug-ins may want to use a function. For example, the `xbmc_active_player` function from `xbmc.py` is added as a member function of the bot. This means the function can be called from any plug-in with `bot.xbmc_active_player()`. Functions using `@botfunc` are never called by the bot; they are only potentially called by plug-ins.

```
from sibyl.jabberbot import botfunc

@botfunc
def get_config(bot,opt):
  return getattr(bot,opt)
```

The bot is always passed as the first parameter, but other than that functions using `@botfunc` can define whatever additional parameters they like. These functions must have unique names across all plug-ins. Duplicates will be overwritten in no particular order.

## botinit

The function will be run during the initialisation of the bot. This is useful for initialising variables or reading data files. These functions are run in `__init__` inside `jabberbot.py`.

```
from sibyl.jabberbot import botinit

@botinit
def init(bot):
  bot.foo = 'bar'
```

These functions must accept exactly 1 parameter, which is the bot itself. Also note that `@botinit` functions are called after config values have already been loaded. Init functions from multiple plug-ins are not guaranteed to execute in a specific order.

## botmucs

The function is run upon successfully joining a MUC. This decorator should be largely irrelevant to most developers and is mostly intended for use inside `sibylbot.py`. These functions are run inside `_muc_join_success` inside `jabberbot.py`.

## botmucf

Same as `botmucs` but upon failing to join a room. Is run inside `_muc_join_failure` inside `jabberbot.py`.

## botmsg

The function will be run upon receiving an XMPP message stanza. This could be used to implement custom triggers, for example. These functions are run in `callback_message` inside `jabberbot.py`.

```
from sibyl.jabberbot import botmsg

@botmsg
def replace(bot,mess,text):
  if 'emacs' in text.lower():
    return 's/emacs/vi/'
```

These functions must accept exactly 3 parameters: `bot` is the bot itself, `mess` is an [XMPPpy Message object](http://xmpppy.sourceforge.net/apidocs/xmpp.protocol.Message-class.html), and `text` is `None` if no command will be run or a string containing the command name and args. Thus functions can decide not to execute if the invoking message will run a command.

## botpres

The function will be run upon receiving an XMPP presence stanza. This can be used, for example, to track the status of users or subscriptions. These functions are called in `callback_presence` inside `jabberbot.py`.

```
from sibyl.jabberbot import botpres

@botpres
def hello(bot,pres):
  if pres.getType()=='available':
    return 'Hello %s!' % pres.getFrom()
```

They must accept exactly 2 parameters: `bot` is the bot itself and `pres` is an [XMPPpy Presence object](http://xmpppy.sourceforge.net/apidocs/xmpp.protocol.Presence-class.html). Also relevant for users working with presence stanzas is the dictionary `bot.seen`.

## botidle

The function will be called in the bot's idle loop, or approximately once per second. This can be used to trigger events at specific times. These functions are called in `idle_proc` inside `jabberbot.py`.

```
import time
from sibyl.jabberbot import botidle

@botidle
def chime(bot):
  t = time.localtime()
  if t.tm_min==0:
    return 'Ding! It's %i o'clock!' % t.tm_hour
```

The function must accept only one parameter, which is the bot itself. Functions using `@botidle` should not take long to execute, or else the bot may become slow to respond to messages.

## botconf

The function will return a list of config options that Sibyl will then look for in the config file. These functions are called in `__init__` inside `sibylbot.py`. The config values specified by functions using `@botconf` will all be set to default or read from the config file before `@botinit` functions are called.

```
from sibyl.sibylbot import botconf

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

The function must accept exactly 1 parameter which is the bot itself. It must return a list of dictionaries defining config options. Each dictionary must have the keys `'name'` and `'default'`. Optionally they may also contain `'parse'` and `'valid'`.

The function specified by `'parse'` will be used to convert the string read by the config parser into a usable object. In the above example, the value of `myopt` is converted to a `float`. This function takes 3 parameters, the `Config` object, the name of the option being parsed, and the `value` read from the file. It must return the parsed value. Any exceptions generated inside the parse function will be caught by the config parser and result in the default value for the option being used. The file `config.py` contains the following parse functions: `parse_room`, `parse_log`, `parse_bw`, `parse_bool`, `parse_int`.

The function specified by `'valid'` will be used to check if the value of the option is acceptable. This function takes 2 parameters, the `Config` object and the value read (and optionally parsed) from the config file. It must return True or False depending on if the value is acceptable. It is also helpful to log error messages to alert the user to their mistakes. The file `config.py` contains the following valid functions: `valid_ip`, `valid_file`, `valid_bw`, and `valid_dir`.