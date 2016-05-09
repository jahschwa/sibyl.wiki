### Intro

It can be very helpful to be able to black- or white-list users and for certain commands. Sibyl allows such rules to be created using the `bw_list` param at bot instantiation.

**NOTE:** You should use "real" JIDs for the black/white list. For example, in a MUC, I might appear as `room@mucserver.com/nickname` even though I'm logged in as `user@myserver.com`. In general you should specify entries using the "real" (latter) example.

### Syntax

The `bw_list` option is a list of rules separated by semi-colons. Each rule must contain 3 values separated by spaces. The first value is either `b` or `w` to signify either blacklisting or whitelisting. The second value is a JID (i.e. username) of an XMPP friend or `*` meaning everyone. Note that in general you should not include resources in this parameter. Multiple JIDs can be specified in a single rule by separating them with commas. The third value in is the name of a Sibyl command or `*` meaning every command. Multiple commands can be specified by separating them with commas.

When Sibyl tries to execute a command, it searches through the `bw_list` until it reaches the last applicable rule (i.e. later rules override/supercede earlier rules). The `bw_list` always begins with the rule `w * *` which allows any user to execute any command. For example, the below rules would allow `alice` and `bob` to execute any command, only allow `carol` to execute `play` and `pause`, and not allow `dave` to execute anything. In a real example, `alice` would be replaced with a full JID such as `alice@server.com`.

```
bw_list = b * *;
          w alice,bob *;
          w carol play,pause
```

You can also use Python's `SafeConfigParser` syntax to make rules easier to define. You can create your own custom option and then reference it later with `%(myopt)s`. For example, the below is equivalent to the above:

```
users = alice,bob
cmds = play,pause

bw_list = b * *;
          w %(users)s *;
          w carol %(cmds)s
```

Using the above example, let's look at two commands from two users and see how the logic works. Remember, `w * *` is always the first rule, even if you don't specify it in the config. So we are effectively dealing with the following:

```
w * *;
b * *;
w alice,bob *;
w carol play,pause
```

First, `bob` tries to execute the `play` command. The first rule matches, so he is allowed. The second rule matches, so now he is not allowed. The third rule matches, so now he is allowed. The fourth rule's user does not match, so we ignore it. The final result uses the rule `w alice,bob *` and allows him to execute `play`.

Now `carol` tries to execute the `play` command. First matches, so allowed. Second matches, so not allowed. Third doesn't match user, so ignored (still not allowed). Fourth matches, so allowed. Thus she can execute the command with the rule `w carol play,pause`.

Finally, `carol` tries to execute the `stream` command. First matches, so allowed. Second matches, so not allowed. Third doesn't match user, so ignored (still not allowed). Fourth doesn't match command, so ignored (still not allowed). Thus she is not allowed to execute using the rule `b * *`.

The black/white list shown in the readme is a good default to use, as some commands you likely do not want other users able to execute, especially those that must be enabled with the `chat_ctrl` option. Ideally you want `w * %(admin_usrs)s` to be the very last rule to ensure that admins can, in fact, execute anything.

```
admin_cmds = config,die,join,leave,log,reboot,xbmc
admin_usrs = admin@server.com,someone@server.com
bw_list = b %(admin_cmds)s *;
          w * %(admin_usrs)s
```