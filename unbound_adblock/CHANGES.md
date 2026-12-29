# CHANGES

This file lists changes made to the Ansible role. It follows semantic versioning
guidelines. The content is sorted in reverse chronological order and formatted
to allow easy grepping by scripts.

The headers are:
- bugs
- changes
- enhancements
- features

## 2.2.2 (2026-12-29)

### Enhancements

- Avoid Ansible module `package` to eliminate dependency on Ansible community modules

## 2.2.1 (2026-12-15)

### Enhancements

- Minor script improvements

## 2.2.0 (2026-10-21)

### Changes

- Add support for OpenBSD 8.0
- Drop support for OpenBSD 7.8

## 2.1.0 (2026-05-20)

### Changes

- Add support for OpenBSD 7.9
- Drop support for OpenBSD 7.7

## 2.0.0 (2025-11-09)

### Changes

- Rename parameter from `unbound_adblock_monitor_mail_from_address` to `unbound_adblock_mail_from_address`
- Rename parameter from `unbound_adblock_monitor_mail_to_address` to `unbound_adblock_mail_to_address`
- Rename parameter from `unbound_adblock_monitor_mail_state` to `unbound_adblock_mail_state`
- Rename parameter from `unbound_adblock_monitor_prom_state` to `unbound_adblock_prometheus_state`
- Rename parameter from `unbound_adblock_monitor_prom_textfile_collector` to `unbound_adblock_prometheus_textfile_collector`

## 1.5.0 (2025-10-22)

### Changes

- Add support for OpenBSD 7.8
- Drop support for OpenBSD 7.6

## 1.4.0 (2025-05-10)

### Changes

- Add support for OpenBSD 7.7
- Drop support for OpenBSD 7.5

## 1.3.0 (2024-10-11)

### Changes

- Add support for OpenBSD 7.6
- Drop support for OpenBSD 7.4

## 1.2.0 (2024-04-06)

### Changes

- Add support for OpenBSD 7.5
- Drop support for OpenBSD 7.3

## 1.1.0 (2023-10-19)

### Changes

- Add support for OpenBSD 7.4
- Drop support for OpenBSD 7.2

## 1.0.2 (2023-10-16)

### Enhancements

- Minor Ansible style improvements

## 1.0.1 (2023-08-16)

### Enhancements

- Overhaul script

## 1.0.0 (2023-08-08)

### Changes

- Turn string state parameters into boolean

## 0.2.1 (2023-06-26)

### Enhancements

- Remove role dependency and add package task instead

## 0.2.0 (2023-04-10)

### Changes

- Add support for OpenBSD 7.3
- Drop support for OpenBSD 7.1

## 0.1.0 (2022-10-25)

### Features

- Initial release
