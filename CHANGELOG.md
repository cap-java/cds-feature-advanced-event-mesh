# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Security

- Queue attributes `permission`, `owner`, `ingressEnabled` and `egressEnabled` configured in `cds.messaging.services.<key>.queue.config` are no longer overwritten, so queues can be restricted to their owner (`owner` + `permission: no-access`). Dead message queues inherit `owner` and `permission` from the main queue.
- A warning is logged when a queue is created that is not restricted to its owner (`owner` + `permission: no-access`).

## Version 1.0.1 - 2026-06-08

### Changed

 - Updated various dependency versions.

## Version 1.0.0 - 2025-09-29

### Added

- Configuration option `cds.messaging.services.<key>.connection.properties.subaccountId` for subaccount cross-consumption
- Configuration option `cds.messaging.services.<key>.connection.properties.skipManagement` to skip creation of queue and subscription

## Version 0.1.0 - 2025-04-25

### Added

- Initial release
