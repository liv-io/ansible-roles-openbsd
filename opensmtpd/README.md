# opensmtpd

## Description

smtpd is a Simple Mail Transfer Protocol (SMTP) daemon which can be used
as a machine's primary mail system.

For more information on the usage and available configuration options,
consult the following sections.

## Usage

### Install

```
- hosts: all
  roles:
    - role: opensmtpd
  vars:
    opensmtpd_state: 'install'
```

### Enable

```
- hosts: all
  roles:
    - role: opensmtpd
  vars:
    opensmtpd_state: 'enable'
    opensmtpd_root_mail_address: 'root@domain.tld'
```

### Disable

```
- hosts: all
  roles:
    - role: opensmtpd
  vars:
    opensmtpd_state: 'disable'
    opensmtpd_root_mail_address: 'root@domain.tld'
```

### Remove

```
- hosts: all
  roles:
    - role: opensmtpd
  vars:
    opensmtpd_state: 'remove'
```

### Inactive

```
- hosts: all
  roles:
    - role: opensmtpd
  vars:
    opensmtpd_state: 'inactive'
```

## Parameters

### Role

`opensmtpd_state`

    Description: Control the state of the role.
    Required   : False
    Value      : Predetermined
    Type       : String
    Default    : 'enable'
    Options    :
      Install : 'true' | 'yes' | 'install'
      Enable  : 'start' | 'on' | 'enable'
      Disable : 'stop' | 'off' | 'disable'
      Remove  : 'false' | 'no' | 'remove'
      Inactive: 'quiesce' | 'inactive'

`opensmtpd_credentials`

    Description: Define the 'opensmtpd_credentials' option.
                 Use `smtpctl encrypt`
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: |
        user@example.com  $2b$09$GmF7KGWMlL9A1rGZ0RmfSu8TSyvR7FFKX1HamoUO6zIrI6rtTpbPW
        admin@example.com  $2b$09$PrHJyMPx1aWSgnKHv6Tar.CnVRePm74PKMx1T97PZVNvq3qPOvCeC
      None: ''

`opensmtpd_config`

    Description: Define the 'opensmtpd_config' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : |
      table aliases file:/etc/mail/aliases
      listen on socket
      listen on lo0
      action "local" mbox alias <aliases>
      action "outbound" relay host smtp://mail
      match from local for local action "local"
      match from local for any action "outbound"
    Options    :
      Examples: |
        pki mail.example.com cert "/etc/lego/certificates/mail.example.com.crt"
        pki mail.example.com key  "/etc/lego/certificates/mail.example.com.key"

        smtp max-message-size 65M
        queue compression

        table aliases       file:/etc/mail/aliases
        table credentials   file:/etc/mail/credentials
        table vsenders      file:/etc/mail/vsenders
        table vdomains      file:/etc/mail/vdomains
        table vusers        file:/etc/mail/vusers
        table whitelist_ips file:/etc/mail/whitelist-ips

        filter "greylist" proc-exec "/usr/local/libexec/smtpd/filter-spfgreylist -passtime 120 -wl-domain /etc/mail/whitelist-domains -wl-ip /etc/mail/whitelist-ips"

        listen on lo0
        listen on socket tag SOCKET
        listen on egress port 25 tls pki mail.example.com hostname mail.example.com filter "greylist"
        listen on egress port 465 smtps pki mail.example.com hostname mail.example.com auth <credentials> senders <vsenders> masquerade mask-src
        listen on egress port 587 tls-require pki mail.example.com hostname mail.example.com auth <credentials> senders <vsenders> masquerade mask-src

        action "local_mail" mbox alias <aliases>
        action "dovecot_lda" mda "/usr/local/libexec/dovecot/dovecot-lda -f '%{sender}' -d '%{dest}'" virtual <vusers>
        action "outbound" relay helo mail.example.com

        match from any for domain <vdomains> action "dovecot_lda"
        match from local for local action "local_mail"
        match auth from any for any action "outbound"
        match tag SOCKET from local for any action "outbound"

`opensmtpd_monit_state`

    Description: Control the 'opensmtpd_monit_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`opensmtpd_pf_filters`

    Description: Define the 'opensmtpd_pf_filters' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : |
      pass in inet proto tcp from { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 } to port { 25, 465, 587 } # smtp from internal private addresses
      pass in inet6 proto tcp from fc00::/7 to port { 25, 465, 587 } # smtp from unique local addresses
      pass out inet proto tcp to { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 } port { 25, 465, 587 } # smtp to internal private addresses
      pass out inet6 proto tcp to fc00::/7 port { 25, 465, 587 } # smtp to unique local addresses
    Options    :
      Examples: |
        pass in inet proto tcp from 10.0.0.0/8 to port { 25, 465, 587 } # smtp from internal-networks
        pass out inet proto tcp to 10.0.0.0/8 port { 25, 465, 587 } # smtp to internal-networks

`opensmtpd_pf_state`

    Description: Control the 'opensmtpd_pf_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`opensmtpd_root_mail_address`

    Description: Define the 'opensmtpd_root_mail_address' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : "root@{{ansible_domain}}"
    Options    :
      Examples: 'root@domain.tld' | 'admin@domain.tld' | 'user@domain.tld'

`opensmtpd_vdomains`

    Description: Define the 'opensmtpd_vdomains' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: |
        example.com
        example.org
      None: ''

`opensmtpd_vsenders`

    Description: Define the 'opensmtpd_vsenders' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: |
        user@example.com    user@example.com, info@example.com
        admin@example.com   admin@example.com, root@example.com
      None: ''

`opensmtpd_vusers`

    Description: Define the 'opensmtpd_vusers' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: |
        # mailboxes
        user@example.com  vmail
        admin@example.com vmail
        # aliases
        info@example.com       user@example.com
        abuse@example.com      admin@example.com
        hostmaster@example.com admin@example.com
        postmaster@example.com admin@example.com
        root@example.com       admin@example.com
      None: ''

`opensmtpd_whitelist_domains`

    Description: Define the 'opensmtpd_whitelist_domains' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: |
        github.com
        gmail.com
      None: ''

`opensmtpd_whitelist_ips`

    Description: Define the 'opensmtpd_whitelist_ips' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: |
        127.0.0.1
      None: ''

## Conflicts

## Dependencies

### Packages

`opensmtpd-filter-spfgreylist`

    Version: >= 1.0.0
    Name   :
      OpenBSD 7.9: 'opensmtpd-filter-spfgreylist'
      OpenBSD 8.0: 'opensmtpd-filter-spfgreylist'

## Requirements

### Control Node

`ansible`

    Version: >= 2.15.0

### Managed Node

`python`

    Version: >= 3.10.0

## Support

### Operating Systems

`openbsd`

    Version: 7.9
    Version: 8.0
