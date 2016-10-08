The first place to look is your log file, which by default is in
`data/sibyl.log` unless changed with the `log_file` config option. By default
sibyl logs at level `INFO`, which should have at least some helpful
information.

## Interpreting the Log

When you start Sibyl, it will create 2 sections divided by hyphens. The first
logs bot initialisation such as loading config options and plug-ins. The second
begins after the bot has connected, and will show chat commands and errors
encountered during normal operation.

### Log Entries

The log file has a very simple structure that gives a bunch of info. The first
line below is a sample log line, and the one following gives brief explanations:

```
2016-08-14 21:07:06 | sibylbot | CRI | SibylBot starting...

timestamp           | module   | lvl | message
```

The `timestamp` is exactly as it sounds, and will be in local time. The `module`
column notes from what module the message was logged; for example, it could also
be `config` or `xmpp`. The third column contains the level of the message, which
can be (in order of increasing severity):

 - `DEB` - `logging.DEBUG` - debug message to help with troubleshooting
 - `INF` - `logging.INFO` - similar to debug, but might be interesting in general
 - `WAR` - `logging.WARNING` - something went wrong, but you can probably ignore it
 - `ERR` - `logging.ERROR` - something went wrong, and it's probably important
 - `CRI` - `logging.CRITICAL` - something very important happened, possibly killing the bot

The final column is just the `message` itself, hopefully some helpful text.

### Enabling Debug Logging

Simply set `log_level = debug` in your `sibyl.conf`. You can also enable log
messages from the `requests` module with `log_requests = True` and the
`urllib3` module with `log_urllib3 = True`. Some protocols also provide debug
logging, for example `xmpp_debug = True`.

## Diagnosing Problems

It may be useful to run Sibyl directly from the command line to catch import
errors and some other problems. This is especially true if you normally start
Sibyl as a service or daemon, which sometimes hides useful info. You can easily
run Sibyl with `python /path/to/run.py`. You can also specify a config file if
necessary: `python /path/to/run.py -c /path/to/sibyl.conf`.

### A Chat Command Doesn't Work

In most cases this will show up in the log looking something like:

```
2016-08-14 21:09:25 | sibylbot | ERR | Error while executing cmd "error":
2016-08-14 21:09:25 | sibylbot | ERR |   ZeroDivisionError: integer division or modulo by zero
```

If you have `log_level = debug` set, then there will also be a full traceback of
the error, which is incredibly useful for figuring out exactly what went wrong.
If you can't debug it yourself, you should contact the writer of the plug-in.

### Sibyl Fails to Start

The end of your log file should have something helpful in it, for example:

```
2016-08-14 21:50:16 | config   | CRI | Missing required option "chat_proto" 
2016-08-14 21:50:16 | sibylbot | CRI | Error parsing config file; exiting
```

Most of these errors will be due to bad config options; the problems will be
noted in the log. It's also possible you could be missing dependencies that
Sibyl needs to work. Make sure you installed everything in the [README][read]
and for the [Protocol][proto] you are using.

### Sibyl Exits During Operation

In this case, something unexpected happened. This should almost never be caused
by a chat command. Most of the time the end of the log will contain something
like below, with useful debugging information where the `...` is:

```
2016-08-14 21:16:03 | sibylbot | CRI | UNHANDLED: Exception
...
2016-08-14 21:16:03 | sibylbot | CRI | Please consider reporting the above error to the developers.
```

### You See a UnicodeDecode Error

This can be encountered when using the library plug-in. In most cases this is
solved by setting your locale. For more information see
[the unicode section on the library page][unicode].

## Developers

You may find it useful to set `catch_except = False` in the config. This wil
stop Sibyl from catching exceptions thrown by plug-ins, printing a full
traceback at the end of the log and killing the bot.

 [read]: https://github.com/TheSchwa/sibyl/blob/master/README.md
 [proto]: https://github.com/TheSchwa/sibyl/wiki/Protocols
 [unicode]: https://github.com/TheSchwa/sibyl/wiki/Library#unicode-considerations
