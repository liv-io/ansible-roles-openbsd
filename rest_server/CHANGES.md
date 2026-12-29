# CHANGES

This file lists changes made to the Ansible role. It follows semantic versioning
guidelines. The content is sorted in reverse chronological order and formatted
to allow easy grepping by scripts.

The headers are:
- bugs
- changes
- enhancements
- features

## 0.15.0-2 (2026-12-29)

### Enhancements

- Avoid Ansible module `package` to eliminate dependency on Ansible community modules

## 0.15.0-1 (2026-11-24)

### Features

- Update rest-server to version 0.15.0

## 0.14.0-7 (2026-10-21)

### Changes

- Add support for OpenBSD 8.0
- Drop support for OpenBSD 7.8

## 0.14.0-6 (2026-05-26)

### Enhancements

- Improve monit connectivity check

## 0.14.0-5 (2026-05-26)

### Enhancements

- Improve monit connectivity check

## 0.14.0-4 (2026-05-20)

### Changes

- Add support for OpenBSD 7.9
- Drop support for OpenBSD 7.7

## 0.14.0-3 (2025-11-09)

### Changes

- Rename parameter from `rest_server_monitor_monit_state` to `rest_server_monit_state`

## 0.14.0-2 (2025-10-22)

### Changes

- Add support for OpenBSD 7.8
- Drop support for OpenBSD 7.6

## 0.14.0-1 (2025-06-01)

### Changes

- Change versioning

### Features

- Update rest-server to version 0.14.0

## 2.3.0 (2025-05-10)

### Changes

- Add support for OpenBSD 7.7
- Drop support for OpenBSD 7.5

## 2.2.0 (2024-10-11)

### Changes

- Add support for OpenBSD 7.6
- Drop support for OpenBSD 7.4

## 2.1.0 (2024-07-26)

### Features

- Update rest-server to version 0.13.0

## 2.0.0 (2024-07-15)

### Changes

- Remove option `--no-auth`

### Features

- Add option `--append-only`
- Add option `--htpasswd-file /etc/rest-server/htpasswd`
- Add option `--private-repos`

### Enhancements

- Update rest-server to version 0.12.1

## 1.3.0 (2024-04-06)

### Changes

- Add support for OpenBSD 7.5
- Drop support for OpenBSD 7.3

## 1.2.0 (2024-03-12)

### Bugs

- Fix `monit` check task

### Features

- Add parameter `rest_server_pf_filters`
- Add parameter `rest_server_pf_state`

## 1.1.0 (2023-10-19)

### Changes

- Add support for OpenBSD 7.4
- Drop support for OpenBSD 7.2

## 1.0.2 (2023-10-16)

### Enhancements

- Minor Ansible style improvements

## 1.0.1 (2023-08-16)

### Bugs

- Update monit tasks according to different states

## 1.0.0 (2023-08-08)

### Changes

- Turn string state parameters into boolean

## 0.3.1 (2023-06-26)

### Enhancements

- Remove role dependency and add package task instead

## 0.3.0 (2023-04-24)

### Features

- Update rest-server to version 0.12.0

## 0.2.0 (2023-04-10)

### Changes

- Add support for OpenBSD 7.3
- Drop support for OpenBSD 7.1

## 0.1.0 (2022-10-22)

### Features

- Initial release
