ansible-mailgun
===============

This role configures postfix to use [Mailgun](http://mailgun.com) for outgoing
email on Linux servers.

Requirements
------------

ansible-core 2.15 or later. Tested on Ubuntu 24.04 and 26.04 (Postfix 3.8 and 3.10).

The original role, major/ansible-mailgun, is archived: this fork is maintained instead.

Role Variables
--------------

The variables for this role are found within `defaults/main.yml` and include
the following:

* _mailgun_username_ - your Mailgun SMTP username
* _mailgun_password_ - your Mailgun SMTP password
* _mailgun_smtp_ - the Mailgun SMTP, default is smtp.mailgun.org, for EU use smtp.eu.mailgun.org
* _mailgun_port_ - the Mailgun SMTP port, default is 587
* _mailgun_sasl_passwd_path_ - where the credentials are written (mode 0600), default is /etc/postfix/sasl_passwd
* _mailgun_sasl_map_type_ - the Postfix map type of that file, compiled by postmap: hash (default), btree, lmdb
  or cdb
* _root_forward_ - optional, where root's email goes

The credentials are no longer written in `main.cf`, which every local user can read: the role replaces the
`smtp_sasl_password_maps = static:...` line of its older versions.

**Please note:** This is your SMTP username/password combination, not the
credentials you use to access the Mailgun dashboard on the website. The SMTP
credentials should be different for each domain you host and they're found
here:

    https://mailgun.com/app/domains/{your-domain-name}

Dependencies
------------

This role has no dependencies.

License
-------

Apache 2.0

Author Information
------------------

[Major Hayden](http://majorhayden.com)
