Sibyl plug-ins are simple python scripts. Their filename must end in `.py` in
order for Sibyl to load them. Plug-in files can contain anything, such as extra
helper functions. But only functions using one of Sibyl's decorators will be
loaded by Sibyl. All decorators can be imported from `lib/decorators.py`, for
example `from lib.decorators import botcmd`. The most commonly used decorators
are `botcmd`, `botinit`, and `botconf`. You should also take a look at the
[Protocol][proto] page for information on the protocols API.

## Decorators

You can do anything you want inside a plug-in, but Sibyl will only load those
functions that have a decorator from `lib.decorators`. Function names do not
have to be unique across plug-ins, except for chat commands using `@botcmd` and
bot functions using `@botfunc`. Decorated functions are stored in a dictionary,
except for `@botfunc` functions which are stored as members of the bot itself.
For detailed explanations of each decorator, go [here][dec].

## Persistent Variables

Plug-ins are more than welcome to add their own member variables to the bot
object, but to ensure no conflicts, they must use the `add_var` method. This
will log helpful messages and prevent the bot from starting if needed. For
example, to add the member variable `foo` with default `bar`:

```
from lib.decorators import botinit

@botinit
def init(bot):
  bot.add_var('foo','bar')
```

This variable can then be accessed and modified from anywhere else in the
plug-in as `bot.foo`. If no default value is specified, the variable will be
initialised to `None`.

## Adding Config Options

It is very easy to add your own custom config options, all you have to do is use
the `@botconf` decorator. Functions using it must return a dictionary or list of
dictionaries with the following keys:

 - `name` - the name of the option (e.g. `'username'`)
 - `default` - the default value of the option (default: `None`)
 - `req` - if True, this config option must be set by the user or the bot will fail (default: `False`)
 - `parse` - a function to parse the value string to an object (default: `None`)
 - `valid` - a function to validate that the result of `parse` makes sense (default: None)

Only the `name` field is required, all other fields are optional. Config
options can then be accessed and modified using `bot.opt('my_age')`. For
example:

```
from lib.decorators import botconf

@botconf
def conf(bot):
  return {'name':'my_age','default':42}

@botcmd
def age(bot,mess,args):
  return bot.opt('my_age')
```

### Parsing

After Sibyl reads the contents of the config file, the values of every option
are strings. If, for example, you want `my_age` to end up as `12` rather than
`'12'`, you would want to create a parse function. If the parse function raises
an exception, then the default value (or `None` if not specified) will be used.

```
def parse_age(conf,opt,val):
  return int(val)
```

Config parse functions must accept the 3 parameters shown above. The `conf`
parameter is the `lib.config.Config` object. The `opt` parameter is the name
of the config option being parsed. The `val` parameter is the value for that
option, as a string, that was found in the config file. The function must return
the parsed version of `val`. There are some pre-defined parse functions in
`lib.config.Config` that you might find useful, namely `parse_bool` and
`parse_int`.

These can be used easily, and would be specified in the `@botconf` function, for
example by adding the following to the returned dictionary:
`'parse':bot.conf.parse_int'`.

### Validating

After sibyl parses all of the config options, some options may need additional
checking. For example, you might want to make certain that a file can be written
or that an integer is in a certain range. This can be done with a validator
function. These should not raise exceptions, and should return a boolean for
whether the given value is valid or not. In this case, since we parsed the
value for `my_age` into an `int` before, the validation would look like:

```
def valid_age(conf,val):
  return (val>0)
```

Config valid functions must accept the 2 parameters shown above. The `conf`
parameter is the `lib.config.Config` object. The `val` parameter is the value
for the current config option, already parsed if needed. The function must
return `True` or `False`. There are some pre-defined valid functions in
`lib.config.Config` that you might find useful, namely `valid_ip`, `valid_file`,
and `valid_dir`.

We would specify the above validator function inside the `@botconf` function by
adding the following to the dictionary: `'valid':valid_age`.

## Running Another Command

Sometimes it is conventient to run a chat command from inside a plug-in. To make
this easier, Sibyl has the `run_cmd` method. A trivial example is shown below.

```
import time
from lib.decorators import botcmd

@botcmd
def tellall(bot,mess,args):
  """tell all users something next time they join the room"""
  
  users = mess.get_from().get_room().get_occupants()
  for user in users:
    bot.run_cmd('tell',[args],mess)
```

The `run_cmd` function has 1 required argument and 2 optional kwargs. The first
argument is the name of the chat command to run. The `args` option allows you to
send a list of args to the command (default `[]`). The `mess` option allows you
to pass a `Message` object to the command (default `None`).

Note that many `@botcmd` functions return a string that would normally be sent
to the user. If you want this to happen while using `run_cmd`, you must catch
its return value and either return it or send it yourself.

## Dependencies

Many plug-ins may require others to work. For example, the bookmark plugin
couldn't do much without library or xbmc. There are two ways to specify this,
both simply special variables.

```
__depends__ = ['library','bookmark']
__wants__ = ['room']
```

Any plug-ins specified in the `__depends__` variable should be required for
your plug-in to work at all. If any of them are missing when the bot is
initialising, the failed dependency will be logged and the bot will fail to
start. On the other hand, the `__wants__` variable should be used for plug-ins
that enhance functionality but are not required. Missing plug-ins included here
will just result in an error message in the logs. It is up to the developer to
check if plug-ins specified in `__wants__` have been loaded or not.

```
if not bot.has_plugin('xbmc'):
  return 'This feature not available because the "xbmc" plugin is missing.'
```

Conveniently, you can check using `SibylBot.has_plugin` as shown above.

[proto]: https://github.com/TheSchwa/sibyl/wiki/Dev-Protocols
[dec]: https://github.com/TheSchwa/sibyl/wiki/Dev-Decorators
