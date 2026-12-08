# httpd

## Description

The httpd daemon is an HTTP server with FastCGI and TLS support.

For more information on the usage and available configuration options,
consult the following sections.

## Usage

### Install

```
- hosts: all
  roles:
    - role: httpd
  vars:
    httpd_state: 'install'
```

### Enable

```
- hosts: all
  roles:
    - role: httpd
  vars:
    httpd_state: 'enable'
```

### Disable

```
- hosts: all
  roles:
    - role: httpd
  vars:
    httpd_state: 'disable'
```

### Remove

```
- hosts: all
  roles:
    - role: httpd
  vars:
    httpd_state: 'remove'
```

### Inactive

```
- hosts: all
  roles:
    - role: httpd
  vars:
    httpd_state: 'inactive'
```

### Config

```
vars:
  httpd_config:
    - name: 'example.com'
      alias: ['www.example.com']
      port: 80
      state: True
      hsts_state: True
      xss_protection_state: True
      config: |
        location * {
            block return 301 "https://$HTTP_HOST$REQUEST_URI"
        }

    - name: 'www.example.com'
      port: 443
      state: True
      hsts_state: True
      xss_protection_state: True
      tls_certificate: '/etc/lego/certificates/www.example.com.crt'
      tls_key: '/etc/lego/certificates/www.example.com.key'
      config: |
        location * {
            block return 301 "https://example.com$REQUEST_URI"
        }

    - name: 'example.com'
      port: 443
      state: True
      hsts_state: True
      xss_protection_state: True
      tls_certificate: '/etc/lego/certificates/example.com.crt'
      tls_key: '/etc/lego/certificates/example.com.key'
      root: '/html/web.example.com'
      config: |
        location "/downloads/*" {
            directory auto index
        }
```

## Parameters

### Config

`alias`

    Description: Define the 'alias' option.
    Required   : False
    Value      : Arbitrary
    Type       : Array
    Default    : []
    Options    :
      Examples: ['domain.tld', 'www.domain.tld', 'web.domain.tld]
      None    : []

`config`

    Description: Define the 'config' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: |
        location "/downloads/*" {
            directory auto index
        }
      None: ''

`hsts_max_age`

    Description: Set the 'hsts_max_age' option.
    Required   : False
    Value      : Arbitrary
    Type       : Integer, String
    Default    : "{{httpd_hsts_max_age}}"
    Options    :
      Examples: 15768000 | 31536000 | 47304000

`hsts_preload`

    Description: Control the 'hsts_preload' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`hsts_state`

    Description: Control the 'hsts_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`name`

    Description: Define the 'name' option.
    Required   : True
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: 'host.domain.tld'

`port`

    Description: Set the 'port' option.
    Required   : True
    Value      : Arbitrary
    Type       : Integer, String
    Default    : ''
    Options    :
      Examples: '80' | '8080' | '443' | 8443'

`root`

    Description: Define the 'root' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: '/html/example.com'
      None    : ''

`tls_certificate`

    Description: Define the 'tls_certificate_file' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: '/etc/ssl/example/host.domain.tld.crt'
      None    : ''

`tls_key`

    Description: Define the 'tls_key' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : ''
    Options    :
      Examples: '/etc/ssl/example/host.domain.tld.key'
      None    : ''

`tls_ecdhe`

    Description: Define the 'tls_ecdhe' option.
    Required   : False
    Value      : Arbitrary
    Type       : Array
    Default    : ['X25519MLKEM768', 'X25519', 'P-521', 'P-384']
    Options    :
      Examples: ['X25519MLKEM768']

`tls_protocols`

    Description: Define the 'tls_protocols' option.
    Required   : False
    Value      : Arbitrary
    Type       : Array
    Default    : ['TLSv1.2', 'TLSv1.3']
    Options    :
      Examples: ['TLSv1.3']

`xss_protection_state`

    Description: Control the 'xss_protection_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

### Role

`httpd_state`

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

`httpd_config`

    Description: Define the 'httpd_config' option.
    Required   : False
    Value      : Arbitrary
    Type       : Array/Hash
    Default    : []
    Options    :
      Examples: [{name: 'example.com', port: 80, state: True, hsts_state: True, xss_protection_state: True}] |
                [{name: 'example.com', port: 443, state: True, hsts_state: True, xss_protection_state: True,
                  tls_certificate: '/etc/lego/certificates/example.com.crt',
                  tls_key: '/etc/lego/certificates/example.com.key',
                  root: '/html/example.com']
      None    : []

`httpd_hsts_max_age`

    Description: Set the 'httpd_hsts_max_age' option.
    Required   : False
    Value      : Arbitrary
    Type       : Integer, String
    Default    : '31536000'
    Options    :
      Examples: '15768000' | '31536000' | '47304000'

`httpd_monit_state`

    Description: Control the 'httpd_monit_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`httpd_pf_filters`

    Description: Define the 'httpd_pf_filters' option.
    Required   : False
    Value      : Arbitrary
    Type       : String
    Default    : |
      pass in inet proto tcp from { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 } to port { 80, 443 } # http, https from internal private addresses
      pass in inet6 proto tcp from fc00::/7 to port { 80, 443 } # http, https from unique local addresses
    Options    :
      Examples: |
        pass in inet proto tcp from 10.0.0.0/8 to port { 80, 443 } # http, https from internal-networks

`httpd_pf_state`

    Description: Control the 'httpd_pf_state' option.
    Required   : False
    Value      : Predetermined
    Type       : Boolean
    Default    : False
    Options    : True | False

`httpd_tls_ecdhe`

    Description: Define the 'httpd_tls_ecdhe' option.
    Required   : False
    Value      : Arbitrary
    Type       : Array
    Default    : ['X25519MLKEM768', 'X25519', 'P-521', 'P-384']
    Options    :
      Examples: ['X25519MLKEM768']

`httpd_tls_protocols`

    Description: Define the 'httpd_tls_protocols' option.
    Required   : False
    Value      : Arbitrary
    Type       : Array
    Default    : ['TLSv1.2', 'TLSv1.3']
    Options    :
      Examples: ['TLSv1.3']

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
