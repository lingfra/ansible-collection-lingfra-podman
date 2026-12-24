<!-- BEGIN_ANSIBLE_DOCS -->
# Ansible Role: lingfra.podman.podman_config

Makes the necessary configuration to use Podman on a host.

## Supported Platforms

Not specified.

## Entrypoint `main` - Main entry point for podman_config role

This role does some necessary system configuration for using Podman.
It adds ID ranges in `/etc/subuid` and `/etc/subgid` for the user `containers` to use the user namespace mode `auto` in rootful Podman.
It manages drop-in files in `/etc/containers` for the storage configuration (`storage.conf`), the engine configuration (`containers.conf`) and the registry configuration (`registries.conf`) of Podman, which are set in the inventory with `podman_config_storage_dropins`, `podman_config_containers_dropins` and `podman_config_registries_dropins`.
Podman loads the drop-ins after the main config file in the lexicographic order of their file names, later files override earlier ones (see [**containers-config(5)**](https://github.com/containers/container-libs/blob/main/common/docs/containers-config.5.md)).
All three lists take the same options. Drop-ins are written to `<config>.conf.d`, `<config>.rootful.conf.d`, `<config>.rootless.conf.d` or `<config>.rootless.conf.d/<uid>`, where `<config>` is `storage`, `containers` or `registries`.
All tasks of this role have the tag `podman_config`, e. g. to skip them in a bigger playbook with `--skip-tags podman_config`.
Ansible validates the role variables even if the tag is skipped. Set the tag on the import of the role as well to skip the validation. With `include_role`, the tag is also required on the include to run the role with `--tags podman_config`.

### Options for `main`

#### `podman_config_enable`

Type: `bool`, Default: `True`.

Whether the podman configuration tasks should be run or not. Setting this to `false` results in skipping the include for the configuration tasks. As this role is also used as a dependency, this is a way to disable this role. This could be desired if a custom configuration is made, which conflicts with the configuration provided by this role.

#### `podman_config_storage_dropins`

Type: list of dicts of `podman_config_storage_dropins` [options](#options-for-main--podman_config_storage_dropins), Default: `[]`.

A list of drop-in files for the storage configuration of Podman (see [**containers-storage.conf(5)**](https://github.com/containers/container-libs/blob/main/storage/docs/containers-storage.conf.5.md)). Every entry is written to `/etc/containers/storage.conf.d/<name>.conf` or to the directory of its `scope`. Changing `driver`, `graphroot`, `runroot` or `imagestore` on a host with existing storage can make existing images and containers inaccessible and may require `podman system reset`. The role does not do that.

#### `podman_config_storage_dropins_exclusive`

Type: `bool`, Default: `False`.

Whether `*.conf` files in the storage drop-in directories in `/etc/containers` that are not in `podman_config_storage_dropins` are removed. This includes `storage.conf.d`, `storage.rootful.conf.d`, `storage.rootless.conf.d` and its UID directories. Files in `/usr/share/containers` and in the home directories of users are not touched.

#### `podman_config_containers_dropins`

Type: list of dicts of `podman_config_containers_dropins` [options](#options-for-main--podman_config_containers_dropins), Default: `[]`.

A list of drop-in files for the engine configuration of Podman (see [**containers.conf(5)**](https://github.com/containers/container-libs/blob/main/common/docs/containers.conf.5.md)). Every entry is written to `/etc/containers/containers.conf.d/<name>.conf` or to the directory of its `scope`. String arrays override the ones of earlier files, unless the array ends with `{append: true}`. The options are the same as for `podman_config_storage_dropins`.

#### `podman_config_containers_dropins_exclusive`

Type: `bool`, Default: `False`.

Whether `*.conf` files in the engine drop-in directories in `/etc/containers` that are not in `podman_config_containers_dropins` are removed. This includes `containers.conf.d`, `containers.rootful.conf.d`, `containers.rootless.conf.d` and its UID directories, also files installed by packages or images. Files in `/usr/share/containers` and in the home directories of users are not touched.

#### `podman_config_registries_dropins`

Type: list of dicts of `podman_config_registries_dropins` [options](#options-for-main--podman_config_registries_dropins), Default: `[]`.

A list of drop-in files for the registry configuration of Podman (see [**containers-registries.conf(5)**](https://github.com/containers/container-libs/blob/main/image/docs/containers-registries.conf.5.md)). Every entry is written to `/etc/containers/registries.conf.d/<name>.conf` or to the directory of its `scope`. Drop-ins must use the version 2 format, i.e. `unqualified-search-registries` and `[[registry]]` tables. `[[registry]]` tables with the same `prefix` as in an earlier file replace it, others are added. The options are the same as for `podman_config_storage_dropins`.

#### `podman_config_registries_dropins_exclusive`

Type: `bool`, Default: `False`.

Whether `*.conf` files in the registry drop-in directories in `/etc/containers` that are not in `podman_config_registries_dropins` are removed. This includes `registries.conf.d`, `registries.rootful.conf.d`, `registries.rootless.conf.d` and its UID directories, also files installed by packages, e. g. the short-name aliases of some distributions. Files in `/usr/share/containers` and in the home directories of users are not touched.

### Options for `main` > `podman_config_storage_dropins`

- **`name`** (Type: `str`, **required**).

  The name of the drop-in file without the suffix `.conf`, which is added by the role, because Podman ignores files without it. Only letters, digits, `.`, `_` and `-` are allowed. Use a numeric prefix to control the order, e. g. `50-imagestore`.

- `state` (Type: `str`, Default: `present`).

  Whether the drop-in file should exist. With `absent`, the file is removed and none of `settings`, `content` or `file` must be set.

  _Choices:_ `present`, `absent`

- `scope` (Type: `str`, Default: `all`).

  For which Podman processes the drop-in is loaded. `all` writes to `<config>.conf.d`, which is loaded by rootful and rootless Podman. `rootful` writes to `<config>.rootful.conf.d`, which is only loaded by rootful Podman (UID 0). `rootless` writes to `<config>.rootless.conf.d`, which is only loaded by rootless Podman (UID > 0).

  _Choices:_ `all`, `rootful`, `rootless`

- `uid` (Type: `int`, optional).

  Only loads the drop-in for the rootless Podman of the user with this UID, by writing it to `<config>.rootless.conf.d/<uid>/`. Requires `scope: rootless`.

- `settings` (Type: `dict`, optional).

  The settings of the drop-in as a nested dict, which is rendered as TOML. Dicts become tables (e. g. `storage.options.overlay` becomes `[storage.options.overlay]`), lists that only contain dicts become arrays of tables (e. g. `registry` becomes `[[registry]]`) and all other values are written with their YAML type. Dicts inside other values become inline tables, e. g. `env: ["A=1", {append: true}]` becomes `env = ["A=1", { append = true }]`. Quote values that Podman expects as string, e. g. the string bools `skip_mount_home: "true"`. Mutually exclusive with `content` and `file`.

- `content` (Type: `str`, optional).

  The content of the drop-in as raw TOML, for settings that can not be expressed with `settings`. Mutually exclusive with `settings` and `file`.

- `file` (Type: `str`, optional).

  A file on the Ansible controller that is copied as drop-in, e. g. `"{{ inventory_dir }}/files/storage/50-imagestore.conf"`. Relative paths are searched like the `src` of [**ansible.builtin.copy**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html), i.e. in the `files` directory next to the playbook. Mutually exclusive with `settings` and `content`.

### Options for `main` > `podman_config_containers_dropins`

- **`name`** (Type: `str`, **required**).

  The name of the drop-in file without the suffix `.conf`, which is added by the role, because Podman ignores files without it. Only letters, digits, `.`, `_` and `-` are allowed. Use a numeric prefix to control the order, e. g. `50-imagestore`.

- `state` (Type: `str`, Default: `present`).

  Whether the drop-in file should exist. With `absent`, the file is removed and none of `settings`, `content` or `file` must be set.

  _Choices:_ `present`, `absent`

- `scope` (Type: `str`, Default: `all`).

  For which Podman processes the drop-in is loaded. `all` writes to `<config>.conf.d`, which is loaded by rootful and rootless Podman. `rootful` writes to `<config>.rootful.conf.d`, which is only loaded by rootful Podman (UID 0). `rootless` writes to `<config>.rootless.conf.d`, which is only loaded by rootless Podman (UID > 0).

  _Choices:_ `all`, `rootful`, `rootless`

- `uid` (Type: `int`, optional).

  Only loads the drop-in for the rootless Podman of the user with this UID, by writing it to `<config>.rootless.conf.d/<uid>/`. Requires `scope: rootless`.

- `settings` (Type: `dict`, optional).

  The settings of the drop-in as a nested dict, which is rendered as TOML. Dicts become tables (e. g. `storage.options.overlay` becomes `[storage.options.overlay]`), lists that only contain dicts become arrays of tables (e. g. `registry` becomes `[[registry]]`) and all other values are written with their YAML type. Dicts inside other values become inline tables, e. g. `env: ["A=1", {append: true}]` becomes `env = ["A=1", { append = true }]`. Quote values that Podman expects as string, e. g. the string bools `skip_mount_home: "true"`. Mutually exclusive with `content` and `file`.

- `content` (Type: `str`, optional).

  The content of the drop-in as raw TOML, for settings that can not be expressed with `settings`. Mutually exclusive with `settings` and `file`.

- `file` (Type: `str`, optional).

  A file on the Ansible controller that is copied as drop-in, e. g. `"{{ inventory_dir }}/files/storage/50-imagestore.conf"`. Relative paths are searched like the `src` of [**ansible.builtin.copy**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html), i.e. in the `files` directory next to the playbook. Mutually exclusive with `settings` and `content`.

### Options for `main` > `podman_config_registries_dropins`

- **`name`** (Type: `str`, **required**).

  The name of the drop-in file without the suffix `.conf`, which is added by the role, because Podman ignores files without it. Only letters, digits, `.`, `_` and `-` are allowed. Use a numeric prefix to control the order, e. g. `50-imagestore`.

- `state` (Type: `str`, Default: `present`).

  Whether the drop-in file should exist. With `absent`, the file is removed and none of `settings`, `content` or `file` must be set.

  _Choices:_ `present`, `absent`

- `scope` (Type: `str`, Default: `all`).

  For which Podman processes the drop-in is loaded. `all` writes to `<config>.conf.d`, which is loaded by rootful and rootless Podman. `rootful` writes to `<config>.rootful.conf.d`, which is only loaded by rootful Podman (UID 0). `rootless` writes to `<config>.rootless.conf.d`, which is only loaded by rootless Podman (UID > 0).

  _Choices:_ `all`, `rootful`, `rootless`

- `uid` (Type: `int`, optional).

  Only loads the drop-in for the rootless Podman of the user with this UID, by writing it to `<config>.rootless.conf.d/<uid>/`. Requires `scope: rootless`.

- `settings` (Type: `dict`, optional).

  The settings of the drop-in as a nested dict, which is rendered as TOML. Dicts become tables (e. g. `storage.options.overlay` becomes `[storage.options.overlay]`), lists that only contain dicts become arrays of tables (e. g. `registry` becomes `[[registry]]`) and all other values are written with their YAML type. Dicts inside other values become inline tables, e. g. `env: ["A=1", {append: true}]` becomes `env = ["A=1", { append = true }]`. Quote values that Podman expects as string, e. g. the string bools `skip_mount_home: "true"`. Mutually exclusive with `content` and `file`.

- `content` (Type: `str`, optional).

  The content of the drop-in as raw TOML, for settings that can not be expressed with `settings`. Mutually exclusive with `settings` and `file`.

- `file` (Type: `str`, optional).

  A file on the Ansible controller that is copied as drop-in, e. g. `"{{ inventory_dir }}/files/storage/50-imagestore.conf"`. Relative paths are searched like the `src` of [**ansible.builtin.copy**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html), i.e. in the `files` directory next to the playbook. Mutually exclusive with `settings` and `content`.

### Examples for `main`

```yaml
- name: "Configure Podman"
  hosts: all
  tasks:
    - name: "Import role lingfra.podman.podman_config"
      ansible.builtin.import_role:
        name: lingfra.podman.podman_config
      tags:
        - podman_config
      vars:
        podman_config_storage_dropins_exclusive: true
        podman_config_storage_dropins:
          # store images pulled by rootful Podman on a separate partition
          - name: 50-imagestore
            scope: rootful
            settings:
              storage:
                imagestore: /srv/containers/images
          # for rootful and rootless Podman
          - name: 60-overlay
            settings:
              storage:
                options:
                  additionalimagestores:
                    - /mnt/shared-images
                  overlay:
                    mountopt: "nodev,metacopy=on"
          # only for the rootless Podman of the user with UID 1000
          - name: 50-graphroot
            scope: rootless
            uid: 1000
            settings:
              storage:
                graphroot: /srv/containers/alice
          # raw TOML
          - name: 70-transient
            content: |
              [storage]
              transient_store = true
          # copied from the inventory
          - name: 80-custom
            file: "{{ inventory_dir }}/files/storage/80-custom.conf"
          # remove a drop-in written before
          - name: 40-legacy
            state: absent

        podman_config_containers_dropins:
          - name: 50-engine
            settings:
              containers:
                # appended to the env of earlier files instead of replacing it
                env:
                  - "TZ=Europe/Berlin"
                  - append: true
              engine:
                events_logger: file

        podman_config_registries_dropins:
          - name: 50-mirror
            settings:
              unqualified-search-registries:
                - docker.io
              registry:
                - prefix: docker.io
                  location: docker.io
                  mirror:
                    - location: mirror.example.com
```

## Dependencies

None.

## Project Information

This role is part of the Ansible collection [lingfra.podman][collection_url].
For more information, see the collections [README](../../README.md) file.

[collection_url]: https://github.com/lingfra/ansible-collection-lingfra-podman
<!-- END_ANSIBLE_DOCS -->
