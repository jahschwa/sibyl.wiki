### Intro

It can be very helpful to be able to black- or white-list users and for certain commands. Sibyl allows such rules to be created using the `bw_list` param at bot instantiation.

**NOTE:** You should use "real" JIDs for the black/white list. For example, in a MUC, I might appear as `room@mucserver.com/nickname` even though I'm logged in as `user@myserver.com`. You should specify entries using the "real" (latter) example.

### Syntax

The `bw_list` variables is a list of 3-tuples. The first item in a tuple is either `'b'` or `'w'` to signify either blacklisting or whitelisting. The second item in a tuple is a JID (i.e. username) of an XMPP friend or `'*'` meaning everyone. Note that you should not include resources in this parameter. The third item in a tuple is the name of a Sibyl command or `'*'` meaning every command. The last relevant rule in the `bw_list` is used (i.e. later rules override/supercede earlier rules). The `bw_list` always begins with the rule `('w','*','*')` which allows any user to execute any command.

Here is an example `bw_list` that only allows `admin@xmpp.com` to execute the `die` command:

```
BW_LIST = ([('b','*','die'),
            ('w','admin@xmpp.com','die')])
```

If you want to blacklist everyone by defauly and only allow certain users you can easily do so:

```
BW_LIST = ([('b','*','*'),
            ('w','admin@xmpp.com','*'),
            ('w','friend@xmpp.com','*')])
```