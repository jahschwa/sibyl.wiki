Ever-growing.

* [What does command "X" do?](#what-does-command-x-do)
* [Why can't Sibyl find my files?](#why-cant-sibyl-find-my-files)
* [Can I run Sibyl on a separate machine from XBMC/Kodi?](#can-i-run-sibyl-on-a-separate-machine-from-xbmc-kodi)
* [Can you add "X" feature?](#can-you-add-x-feature)
* [Can I add "X" feature?](#can-i-add-x-feature)
* [How do I get more help?](#how-do-i-get-more-help)

### What does command "X" do?

You can get basic help and usage with `sibyl help commandname`. This will also
tell you what plug-in provides that command. You can get more detailed help
at the [Commands page][cmds] or the individual plug-in pages linked from there.

### Why can't Sibyl find my files?

First check the logs for any errors regarding `library.audio_dirs` and
`library.video_dirs`. If you download a new file you have to `sibyl library
rebuild` for sibyl to see them. If you change either of the config options you
have to restart sibyl (possibly with `sibyl reboot`) and then rebuild the
library. For Windows network shares (or samba on Linux) you need `pysmbc`.

 [cmds]: https://github.com/TheSchwa/sibyl/wiki/Commands

### Can I run Sibyl on a separate machine from XBMC/Kodi?

Yes, but for the `library` and `bookmark` plugins (and parts of the `xbmc`
plugin) to work correctly, you have to make sure the paths match between both
hosts. If not, you can use the `library.remote` config option to translate
between the two. For more details see the [Remote Kodi Instance][remote]
section of the library plugin page.

### Can you add "X" feature?

No guarantees, but you're more than welcome to [create a new issue][issue] and
add the `enhancement` label from the `Labels` dialog on the right side of the
page.

### Can I add "X" feature?

Certainly, get started at the [Development][dev] page. If you want to share it
and maybe get it included in this repo, [create a pull request][pull] when
you're ready. If you don't know what a Pull Request is, read through the
[github help article][help-pull] on the topic.

### How do I get more help?

Most general questions should be answered on the wiki. Bug reports should be
done using this project's issue tracker. Otherwise try the following:

- IRC - `#sibyl` at `irc.freenode.net`
- XMPP - `sibyl@conference.jahschwa.com`
- email - `haas.josh.a@gmail.com`
- Matrix - `#sibyl:terracrypt.net`

 [remote]: https://github.com/TheSchwa/sibyl/wiki/Library#remote-kodi-instance
 [issue]: https://github.com/TheSchwa/sibyl/issues/new
 [dev]: https://github.com/TheSchwa/sibyl/wiki/Dev
 [pull]:https://github.com/TheSchwa/sibyl/compare
 [help-pull]: https://help.github.com/articles/using-pull-requests/
