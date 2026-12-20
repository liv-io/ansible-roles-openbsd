# vmpulsed

## Description

A lightweight OpenBSD service that pulses CPU and memory while idle to keep a VPS responsive.

For more information on the usage and available configuration options,
consult the following sections.

## Usage

### Install

```
- hosts: all
  roles:
    - role: vmpulsed
  vars:
    vmpulsed_state: 'install'
```

### Enable

```
- hosts: all
  roles:
    - role: vmpulsed
  vars:
    vmpulsed_state: 'enable'
```

### Disable

```
- hosts: all
  roles:
    - role: vmpulsed
  vars:
    vmpulsed_state: 'disable'
```

### Remove

```
- hosts: all
  roles:
    - role: vmpulsed
  vars:
    vmpulsed_state: 'remove'
```

### Inactive

```
- hosts: all
  roles:
    - role: vmpulsed
  vars:
    vmpulsed_state: 'inactive'
```

## Parameters

### Role

`vmpulsed_state`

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

`vmpulsed_cache_files`

    Description: List of binaries and libraries to keep in memory cache.
    Required   : False
    Value      : Arbitrary
    Type       : Array
    Default    : []
    Options    :
      Examples: ['/usr/sbin/sshd', '/sbin/pfctl', '/usr/lib/libc.so.*']
      None     : []

`vmpulsed_interval`

    Description: Define the interval.
    Required   : False
    Value      : Arbitrary
    Type       : Integer, String
    Default    : 30
    Options    :
      Examples: 5 | 10 | 15

`vmpulsed_max_load`

    Description: Pulse when max load is below value in percentage.
    Required   : False
    Value      : Arbitrary
    Type       : Integer, String
    Default    : 20
    Options    :
      Examples: 10 | 30

`vmpulsed_monit_state`

    Description: Control the 'vmpulsed_monit_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`vmpulsed_ping_target`

    Description: Define a ping target.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: '1.2.3.4'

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
