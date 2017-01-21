This allows sibyl to execute and reply to e-mails. Best practice is probably to
have a dedicated account that only sibyl uses. It is **HIGHLY RECOMMENDED** that
you use `email.key` to counteract address spoofing.

## Requirements

You just need an e-mail account with IMAP enabled. For config options below,
assume `email.address` is `'sibyl@mymail.com'`.

## Config

### Required

 - `protocols` - include `email`
 - `email.address` - the e-mail account for Sibyl to use
 - `email.password` - the account's password

### Optional

 - `email.key` - if specified, onyl e-mails that contain it will be executed (default `None`)
 - `email.delete` - if `True`, delete e-mails from the server after we read them (default `True`)
 - `email.imap` - IMAP server to use (default: `'imap.mymail.com'`)
 - `email.smtp` - SMTP server to use (default: `'smtp.mymail.com'`)

## Notes

### Security

Plesae note that it is trivial to spoof the sender of an e-mail address.
Therefore using sibyl's `bw_list` on its own is not enough to ensure that spam
mail can't control sibyl. Even if you do use `email.key`, activate this protocol
at your own risk.

## Servers

 - Postfix/Dovecot
 - GMail, Yahoo, Hotmail, etc.

## Clients

 - Thunderbird (Linux/Windows/Mac)
 - Web clients
 - Phone clients

## Credits

 - Author: [TheSchwa](https://github.com/TheSchwa)
