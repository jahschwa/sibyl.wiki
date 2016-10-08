If you would like Sibyl to work with another chat protocol, you just have to
subclass `Protocol` and `User` from `lib.protocols` and define the necessary
functions. Some of this information is available in `lib/protocols.py` itself
as comments. Refer to that file for javadoc-like function signatures. Together,
the `Message`, `User`, `Room`, and `Protocol` classes provide an abstract API
that allows Sibyl to interface with widely varying chat protocols.

## File

In order for sibyl to use the protocol, the file must be in the `protocols/`
directory and named `sibyl_name.py` where `name` is the name of the protocol.
The `name` should be lowercase, and is what users will specify in the
`protocols` option in the config file. For example, you would use
`sibyl_xmpp.py` with `protocols = xmpp`. Each file should only have a single
`Protocol` sub class.

You can use `protocols/skeleton.py` as a base, edit it, and then save it as the
correct file name. Most of the information in the comments from
`lib/protocols.py` is also present in `protocols/skeleton.py`.

## Message

You do not need to implement this class, but you will have to use it when coding
the others. A `Message` object is used to represent pretty much anything
received from the server.

### Creating a New Message

A new message object has the following signature:

`msg = Message(typ,frm,txt,status=None,msg=None,proto=None)`

The first field `typ` can be any of the following enums listed below, along
with their purpose.

```
Message.STATUS    # status updates e.g. 'Available' or 'Away'  
Message.PRIVATE   # private messages between only two people
Message.GROUP     # messages from a chat room
Message.ERROR     # error messages from the server itself
```

The next field `frm` must be a sub-class of `User` and denotes who sent the
message. Then `txt` is the message body, which can be `str` or `unicode`. The
last two parameters are only used for `Message.STATUS` messages. The `status`
argument can be any of the following enums listed below, along with their
purpose.

```
Message.UNKNOWN     # unknown or unlisted status type
Message.OFFLINE     # user is offline
Message.EXT_AWAY    # user is gone for a long period
Message.AWAY        # user is idle
Message.DND         # user does not want to be disturbed
Message.AVAILABLE   # user is available
```

The next argument `msg` is for custom status text, e.g. `Back in 5 minutes` or
`Listening to "Pachelbel's Canon"`. The final parameter `proto` is the name of
the chat protocol that sent the message. In most cases you do not need to set
this manually. On initialisation, a Message's protocol is automatically set
using the filename in which the object was created.

### Methods

A brief description of each method is given below. For signatures see
`lib/protocol.py`. Also note that `type_to_str()` is a static method and so can
be called with `Message.type_to_str()`.

```
get_from()        # return the User sub-class that sent the message
get_text()        # return the message body
set_text(text)    # set the message body
get_type()        # return the typ enum
get_status()      # return the status enum
get_protocol()    # return the name of the protocol
type_to_str(typ)  # return a human-readable str for the given typ enum
```

## Room

Most protocols do not need to sub-class this class, but you will have to use it
when coding the others. A `Room` object is used to represent the name and
associated protocol of a chat room. Two rooms are equal if they have the same
name and protocol.

### Creating a New Room

A new room object has the following signature:

`room = Room(name,nick=None,pword=None,proto=None)`

The first field `name` is the identifier for the room. The next `nick` is the
bot's nick name in the room. The next `pword` is the password used to join the
room. The last `proto` is the same as in `Message`. The `nick` and `pword`
parameters are only relevant when attempting to join a room.

### Methods

A bried description of each method is given below. For signatures see
`lib/protoco.py`.

```
get_name()      # return the name of the room as a string
get_nick()      # return the nick to use when joining
get_password()  # return the password to use when joining
get_protocol()  # return the name of the protocol associated with this room
```

## User

The first class you must override is the `User` class. It creates a `User`
object used to define who sent a `Message`. You must override every method
prefaced with the `@abstractmethod` decorator. Two users should be considered
equal if the same real person is behind both objects. In other words, equality
should ignore resource or device differentiation.

### Creating a New User

The signature for a new `User` is shown below. Note that the `User` class itself
is abstract, and so cannot be directly instantiated. Only sub-classes can create
an object, and so this guide will use `MyUser` as an example sub-class.

`usr = MyUser(user,typ,proto=None)`

The first field `user` is a user name (`str` or `unicode`). The second field
`typ` is either `Message.PRIVATE` or `Message.GROUP` to denote whether this
`User` is in a chat room or not. This is necessary since some protocols like
XMPP change how usernames appear in chat rooms. The last field `proto` is the
same as for `Message`.

Upon object instantiation, the `parse()` method is called, which is where you
should set up the object. The `__init__()` method should not be overwritten, as
it guarantees that the `real` instance variable is set to `None`. You are free
to define any additional instance variables you need in the `parse()` method.

### Methods

Upon instantiation of a new `MyUser` the `parse()` method should read the `str`
passed in the `user` argument and setup the object. Then the rest of the methods
in the `User` class can be used to access information about the user. Methods
and brief explanations are given below. For signatures see `lib/protocol.py`.
The first group are the methods that must be overriden. The second group are
already defined and available for use.

```
parse(user,typ)   # should never be called manually (called on object init)
get_name()        # return a human-friendly name for this User
get_room()        # return the room this User is in or None
get_base()        # return this User as a str without Resource/Device identifier
__eq__(other)     # return True if this User is equal to other else False
__str__()         # return this User as a str

get_real()        # return a User respresenting this User's "real" username
set_real(real)    # set this User's "real" username to be the User real
get_protocol()    # return the name of the associated protocol
__ne__()          # override the != operator to return the oposite of ==
```

### Real Usernames

Some protocols allow users to have custom nick names in chat rooms. Thus a
message received from a user in a chat room can look like it is from a different
person than if the same user had messaged us in private. However, it can be
helpful for the bot to know both pieces of information. The nick name in order
to reply correctly in the chat room, and the "real" user name for things such as
chat command black/white listing. The `real` variable in a `User` object must
always be set. If your protocol implements chat room nick names then code
accordingly. Otherwise, simply use the below code snippet in the `parse()`
function to ensure correct operation.

`self.real = self`

## Protocol

This is where the real work is done in translating from your chosen protocol to
something Sibyl can understand.

### Creating a New Protocol

Although no one should ever need to manually create a `Protocol` object (the
bot does this during start up automatically) it is important to understand how
this happens. Only sub-classes can actually be instantiated, and so this guide
will use `MyProtocol` as an example sub-class. As with the `User` class, you
should not override the `__init__()` method in order to ensure certain things
are available. Upon creation, every `Protocol` sub-class will have the
following instance variables:

```
bot     # the SibylBot object that created this Protocol
log     # the logging.Logger instance for use by this Protocol
```

Instead of overriding `__init__()` you should override the `setup()` method for
any necessary actions on `MyProtocol` instantiation. Note that the above
instance variables already exist and can be used in the `setup()` method.

### Overview

When Sibyl first starts it reads the `protocols` config option and then creates
new `Protocol` objects of the selected types. After other setup, Sibyl calls
the `connect()` method and checks for success. It then joins any rooms listed
in the `rooms` config option using `join_room()`. Finally, Sibyl sits in a
while loop constantly calling the `process()` methods of every protocol. When
the protocol receives messages it processes them, converting relevant info into
`Message` and `User` objects, and finally sending them to sibyl for processing
with `bot._cb_message()`.

Sibyl is built expecting the protocol to queue messages asynchronously in the
background, which are then retrieved synchronously via `process()`. If your
library is not asynchronous by nature, you will have to use the `threading`
module or similar to achieve this functionality. A basic example of doing so is
provided in `example/thread.py`.

### Methods

Protocol setup should be done in the `setup()` method. If you need to access
any config options, you can use the `opt()` method, for example
`self.bot.opt('xmpp.resource')`. Again, see the `lib/protocol.py` file for
method signatures. The first group are the methods that must be overriden. The
second group are already defined and available for use.

```
setup()                     # setup the Protocol (bot and log already defined)
connect()                   # connect to the server or raise exceptions
is_connected()              # return True if connected to the server else False
disconnected()              # called by Sibyl if the bot disconnects
process()                   # process any queued messages and do callbacks
shutdown()                  # called when the bot is exiting
send(text,to)               # send text to the User "to"
broadcast(text,room,frm)    # send text, highlighting every user in the room
join_room(room,nick,pword)  # join the specified room (pword defaults to None)
part_room(room)             # leave the specified room
in_room(room)               # return True if we are in the room else False
get_rooms(in_only)          # return rooms we have joined, depending on in_only
get_occupants(room)         # get the users in a room as a list of User
get_nick(room)              # return our nick name in the given room
get_real(room,nick)         # return the real username for the given nick
get_username()              # return our fully qualified identifier as a string
new_user(user,typ)          # return a new MyUser instance

opt(opt)                    # return the value of the specified config option
```

### Exceptions

There are 4 exceptions defined in `lib/protocol.py` that should be raised at
various points in the `Protocol` sub-class. Your protocol should never raise
an exception other than the ones below. You must catch any exceptions generated
by underlying libraries and re-raise them as one of the below.

```
PingTimeout       # a ping attempt failed (likely in process())
ConnectFailure    # failed to connect or server disconnected
AuthFailure       # login failed due to bad credentials
ServerShutdown    # server shut down (more specific than ConnectFailure)
```

### Callbacks

There are 3 callback functions in `SibylBot` that need to be called by
protocols. They are listed below along with the function that should call them.
For more details see the functions in `lib/protocol.py` and `lib/sibylbot.py`.

```
bot._cb_message(mess)                   process()
bot._cb_join_room_success(room)         join_room()
bot._cb_join_room_failure(room,error)   join_room()
```

Since the `bot` instance variable is always defined, you can call these easily
for example with:

```
def process(self):
  msg = self.conn.next_msg()
  if msg:
    self.bot._cb_message(self.convert_msg(msg))
```

### Config Options

You can define custom config options using the `@botconf` decorator as
described in this [section of the decorators article][conf]. For example:

```
from lib.decorators import botconf

@botconf
def conf(bot):
  return [{'name':'server','default':None,'req':True},
          {'name':'port','default':42}]
```

One more quick note, the `general` plugin has the `config` command, which can be
used in chat to view and edit config options. However, any option whose name
ends with `'password'` will be redacted. Please use this convention to ensure
passwords don't end up in chat.

### Logging

Basic logging can be done using the predefined `log` instance variable, which is
a `logging.Logger` object created by the bot specifically for use by this
protocol. Logging a message is as easy as `self.log.debug('text')`. The
available log levels are (use in place of `debug` in the code snippet):

```
debug     debug message to help with troubleshooting
info      similar to debug, but might be interesting in general
warning   something went wrong, but you can probably ignore it
error     something went wrong, and it's probably important
critical  something very important happened, possibly killing the bot
```

In general, a protocol shouldn't use the `critical` level. Unhandled exceptions
will be caught in `SibylBot` and logged. Example uses are given below:

```
debug     received a presence update
info      successfully joined a room
warning   the server doesn't support encryption
error     kicked from a room
critical  banned from a room
```

 [conf]: https://github.com/TheSchwa/sibyl/wiki/Dev-Decorators#botconf
