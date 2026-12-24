# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- podman_construct: Added service option `auto_update`, which sets `AutoUpdate=`
  in the container quadlet
- Added role podman_auto_update, which manages `podman-auto-update.timer` for
  the system and for users, including an optional `OnCalendar=` override
- Added playbook podman_auto_update
- podman_construct: Fixed named volumes, which failed with an undefined
  variable error
- podman_construct: Services are restarted when their container quadlet changes,
  which also starts them on the first deployment
- podman_construct: Services are restarted when a secret they use changes
- podman_construct: The pod of a construct is restarted when its quadlet changes
- podman_construct: Added the options `restart_on_change` for services and
  `pod_restart_on_change` for constructs to disable these restarts per unit
- podman_construct: Added the variable `podman_construct_restart_on_change` to
  disable these restarts for all units, e. g. during maintenance
- podman_construct: Added service option `timeout_start`, which sets
  `TimeoutStartSec=` in the container quadlet
- podman_config: Added the variable `podman_config_storage_dropins`, which
  manages drop-ins in `/etc/containers/storage.conf.d`,
  `storage.rootful.conf.d` and `storage.rootless.conf.d` (also per UID), set
  as TOML from a dict, as raw content or copied from a file
- podman_config: Added the variable `podman_config_storage_dropins_exclusive`
  to remove storage drop-ins that are not managed by the role
- podman_config: Added the variables `podman_config_containers_dropins` and
  `podman_config_registries_dropins` with the same options, which manage
  drop-ins for `containers.conf` and `registries.conf`, and the matching
  `_exclusive` variables. Dicts inside values of `settings` are rendered as
  TOML inline tables, e. g. for `{append: true}` in string arrays of
  `containers.conf`

## [0.1.0] - 2025-02-02

This version initializes the collection and implements a basic proof of concept
for deploying containerized infrastructure as [Podman
Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
files.

- Added role podman_install
- Added role podman_config
- Added role podman_construct
- Added playbook podman_construct

[Unreleased]: https://github.com/lingfra/ansible-collection-lingfra-podman/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/lingfra/ansible-collection-lingfra-podman/releases/tag/v0.1.0
