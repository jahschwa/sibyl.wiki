Sibyl is pretty easy to extend as long as you're already familiar with python.
If not, try some of these resources:

 - [Official python gettings started][psf]
 - [Codecademy's python course][code]
 - [Interactive python tutorial][learn]

There are two big things you may want to code for sibyl, plugins and protocols.
Brief descriptions can be found below. Also see any of the other dev pages:

 - [Plug-Ins][plug] - writing chat commands or other interesting functions
 - [Decorators][dec] - using hooks to execute functions for triggering events
 - [Protocols][proto] - interfacing sibyl with a new chat protocol
 - [SibylBot][bot] - using sibyl's built-in methods
 - [Unit Tests][tests] - writing and executing test scripts
 - [Examples][ex] - detailed examples for some tasks

## Chat Commands

Writing your own chat commands is pretty simple. To do so you should at least be
familiar with the following. Much of this is also discussed in [Plug-Ins][plug].

 - the `@botcmd`, `@botinit`, and `@botconf` [decorators][dec]
 - returning a string from an `@botcmd` function sends it as a reply to the user
 - methods in the [Message class][msg]
 - methods in [SibylBot][bot]
 - how arguments are parsed from chat messages in [commands][cmds]

## Chat Protocols

Writing a chat protocol plugin is a bit more involved. In general you should
first find an existing python library that implements the protocol (e.g.
`xmpppy` for XMPP/Jabber) and then just wrap its methods to fit with the sibyl
API. For more details read about [writing protocols][proto].

 [psf]: https://www.python.org/about/gettingstarted/
 [code]: https://www.codecademy.com/learn/learn-python
 [learn]: http://www.learnpython.org/

 [plug]: https://github.com/TheSchwa/sibyl/wiki/Dev-Plug-Ins
 [dec]: https://github.com/TheSchwa/sibyl/wiki/Dev-Decorators
 [proto]: https://github.com/TheSchwa/sibyl/wiki/Dev-Protocol
 [bot]: https://github.com/TheSchwa/sibyl/wiki/Dev-SibylBot
 [tests]: https://github.com/TheSchwa/sibyl/wiki/Dev-Tests
 [ex]: https://github.com/TheSchwa/sibyl/wiki/Dev-Examples

 [msg]: https://github.com/TheSchwa/sibyl/wiki/Dev-Protocol#Message
 [cmds]: https://github.com/TheSchwa/sibyl/wiki/Commands
