# dovecot

## Description

dovecot - a secure and highly configurable IMAP and POP3 server

For more information on the usage and available configuration options,
consult the following sections.

## Usage

### Install

```
- hosts: all
  roles:
    - role: dovecot
  vars:
    dovecot_state: 'install'
```

### Enable

```
- hosts: all
  roles:
    - role: dovecot
  vars:
    dovecot_state: 'enable'
    dovecot_postmaster_address: 'root@domain.tld'
```

### Disable

```
- hosts: all
  roles:
    - role: dovecot
  vars:
    dovecot_state: 'disable'
    dovecot_postmaster_address: 'root@domain.tld'
```

### Remove

```
- hosts: all
  roles:
    - role: dovecot
  vars:
    dovecot_state: 'remove'
```

### Inactive

```
- hosts: all
  roles:
    - role: dovecot
  vars:
    dovecot_state: 'inactive'
```

## Parameters

### Role

`dovecot_state`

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

`dovecot_users`

    Description: Define the 'dovecot_users' option.
                 Use `smtpctl encrypt`
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: |
        user@example.com:{BLF-CRYPT}$2b$09$GmF7KGWMlL9A1rGZ0RmfSu8TSyvR7FFKX1HamoUO6zIrI6rtTpbPW
        admin@example.com:{BLF-CRYPT}$2b$09$PrHJyMPx1aWSgnKHv6Tar.CnVRePm74PKMx1T97PZVNvq3qPOvCeC
      None: ''

`dovecot_monit_state`

    Description: Control the 'dovecot_monit_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`dovecot_pf_filters`

    Description: Define the 'dovecot_pf_filters' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : |
      pass in inet proto tcp from { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 } to port 993 # imap from internal private addresses
      pass in inet6 proto tcp from fc00::/7 to port 993 # imap from unique local addresses
    Options    :
      Examples: |
        pass in inet proto tcp from 10.0.0.0/8 to port 993 # imap from internal-networks
        pass out inet proto tcp to 10.0.0.0/8 port 993 # imap to internal-networks

`dovecot_pf_state`

    Description: Control the 'dovecot_pf_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`dovecot_postmaster_address`

    Description: Define the 'dovecot_postmaster_address' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : "root@{{ansible_domain}}"
    Options    :
      Examples: 'root@domain.tld' | 'admin@domain.tld' | 'user@domain.tld'

## Conflicts

## Dependencies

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
