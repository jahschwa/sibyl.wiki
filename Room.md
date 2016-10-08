This plug-in deals with room-specific commands such as broadcasting a message
to all particpants or telling a user something the next time they enter the
room. This also includes the `link_echo` function that parses links and
responds with the title of the webpage.

## Config

- `room.link_echo` - respond to links with the title of the webpage (default: `False`)

## Commands

* [`all`](#all): send a message to everyone in the room - all text
* [`join`](#join): join a room - [room nick pass]
* [`leave`](#leave): leave the specified room - leave [room]
* [`real`](#real): respond with the given nick name's real username - real nick
* [`rejoin`](#rejoin): attempt to rejoin all rooms from the config file
* [`say`](#say): say something in the specified room - say room text
* [`tell`](#tell): respond with text next time the user joins the room - tell nick text

---

### all
`sibyl all text`

Send `text` to every user in the room. For some chat protocols (e.g. XMPP) this
amounts to prefixing the message with the names of every user to highlight them.

---

### join
`sibyl join [roomJID] [nick] [pass]`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

If no arguments are passed (i.e. `sibyl join`), it behaves like `rejoin`.
Otherwise, it joins the MUC specified by `roomJID`. Sibyl's nickname in the
room will be `nick`, or `NICKNAME` if none is specified. Optionally you can
specify a password for the room with `pass`. This command is disabled by
default. To enable it, set `chat_ctrl` to `True`.

---

### leave
`sibyl leave [room]`

This command is disabled by default. To enable it, set `chat_ctrl` to `True`.

Leave the specified room. If no room is provided, leave the current room.

---

### real
`sibyl real nick`

This command only works in rooms.

Most chat protocols allow users to have nick names in rooms that are different
than their usernames. This command finds a room participant's "real" username
if the bot knows it.

---

### rejoin
`sibyl rejoin`

Rejoins the MUC specified in the `run_forever` command.

---

### say
`sibyl room text`

This command only works in rooms.

Have sibyl say `text` in the specified room.

---

### tell
`sibyl nick text`

This command only works in rooms.

The next time the specified nick name joins the current room, sibyl will
highlight the user and send the stored message. The message will also include
the nick name of the user who created it and the time it was created.
