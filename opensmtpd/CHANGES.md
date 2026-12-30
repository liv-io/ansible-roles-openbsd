# CHANGES

This file lists changes made to the Ansible role. It follows semantic versioning
guidelines. The content is sorted in reverse chronological order and formatted
to allow easy grepping by scripts.

The headers are:
- bugs
- changes
- enhancements
- features

## 3.0.2 (2026-12-30)

### Bugs

- Add missing package `opensmtpd-filter-spfgreylist`

### Enhancements

- Add missing SMTP ports (465/tcp, 587/tcp) to PF ruleset
- Add missing SMTP ports (465/tcp, 587/tcp) to monit check

## 3.0.1 (2026-12-09)

### Bugs

- Correct filename of `whitelist-domains` and `whitelist-ips`

### Enhancements

- Improve default OpenSMTPD configuration

## 3.0.0 (2026-12-09)

### Changes

- Redesign to support local MTA, MSA and MX
- Remove parameters `opensmtpd_action_all`, `opensmtpd_action_group`, `opensmtpd_action_host`
- Remove parameters `opensmtpd_listen_all`, `opensmtpd_listen_group`, `opensmtpd_listen_host`
- Remove parameters `opensmtpd_match_all`, `opensmtpd_match_group`, `opensmtpd_match_host`
- Remove parameters `opensmtpd_secrets_all`, `opensmtpd_secrets_group`, `opensmtpd_secrets_host`
- Remove parameters `opensmtpd_table_all`, `opensmtpd_table_group`, `opensmtpd_table_host`

### Features

- Add parameter `opensmtpd_credentials`
- Add parameter `opensmtpd_config`
- Add parameter `opensmtpd_vdomains`
- Add parameter `opensmtpd_vsenders`
- Add parameter `opensmtpd_vusers`
- Add parameter `opensmtpd_whitelist_domains`
- Add parameter `opensmtpd_whitelist_ips`

## 2.2.0 (2026-10-21)

### Changes

- Add support for OpenBSD 8.0
- Drop support for OpenBSD 7.8

## 2.1.2 (2026-05-26)

### Enhancements

- Improve monit connectivity check

## 2.1.1 (2026-05-26)

### Enhancements

- Improve monit connectivity check

## 2.1.0 (2026-05-20)

### Changes

- Add support for OpenBSD 7.9
- Drop support for OpenBSD 7.7

## 2.0.0 (2025-11-09)

### Changes

- Rename parameter from `opensmtpd_monitor_monit_state` to `opensmtpd_monit_state`

## 1.6.1 (2025-10-23)

### Bugs

- Update `aliases` configuration file to ensure compatibility with OpenBSD 7.8

## 1.6.0 (2025-10-22)

### Changes

- Add support for OpenBSD 7.8
- Drop support for OpenBSD 7.6

## 1.5.0 (2025-05-10)

### Changes

- Add support for OpenBSD 7.7
- Drop support for OpenBSD 7.5

## 1.4.0 (2024-10-11)

### Changes

- Add support for OpenBSD 7.6
- Drop support for OpenBSD 7.4

## 1.3.0 (2024-04-06)

### Changes

- Add support for OpenBSD 7.5
- Drop support for OpenBSD 7.3

## 1.2.1 (2024-03-12)

### Bugs

- Fix `monit` and `pf` check task

## 1.2.0 (2024-03-11)

### Bugs

- Fix `monit` check task

### Features

- Add parameter `opensmtpd_pf_filters`
- Add parameter `opensmtpd_pf_state`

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

## 0.2.0 (2023-04-10)

### Changes

- Add support for OpenBSD 7.3
- Drop support for OpenBSD 7.1

## 0.1.0 (2022-10-22)

### Features

- Initial release
