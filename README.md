# Ansible Role: [Adaptix C2](https://adaptix-framework.gitbook.io/adaptix-framework) ([Ludus](https://ludus.cloud))

An Ansible Role that installs [Adaptix Framework](https://adaptix-framework.gitbook.io/adaptix-framework) server and/or client and all [Extensions](https://github.com/Adaptix-Framework/Extension-Kit) on a Debian based Linux host.

<img width="1253" height="784" alt="image" src="https://github.com/user-attachments/assets/34aa3000-3442-4771-ba0e-bec48f8e6f23" />


## Usage
Install on your Ludus with Ansible Galaxy

`ludus ansible role add jessefmoore.ludus_adaptix_c2 -r RANGE_NAME_HERE --force`


### Manual way
Git clone this repo then

Ensure you are the correct user in LUDUS_API_KEY

`ludus user apikey -u STFTEST1`

Add local role:

`ludus ansible role add -d ./ludus_adaptix_c2 -r STFTEST1`

Deploy

`ludus range deploy -r STFTEST1`

By default the server listens on port `4321` and endpoint `/endpoint` with password `pass`. Any username is accepted. You can change these with role variables, see below.

On the client machine, run the command `adaptixclient` to start the GUI, and then log into the server using the settings above (unless changed via variables).

Since AdaptixC2 v1.2, [Extension-Kit](https://github.com/Adaptix-Framework/Extension-Kit) is AxScript based: it is cloned and built on the **server** host and loaded through the profile's `axscripts` list (`extension-kit.axs`), so its commands are available to every connected client automatically. Server data (database, downloads, screenshots) lives in `/opt/adaptix/dist/data/`.

## Requirements

Debian based Linux host (Debian 12+, Ubuntu 24.04+, Kali). The client build downloads Qt 6.9 via `aqtinstall` (~1 GB) because AdaptixC2 v1.2 requires Qt > 6.8, which older distros do not ship in apt.

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

    ludus_adaptix_c2_version: 2c1484626f19c65988121de653f4eac51f390b42 # v1.2 2026-03-04
    ludus_adaptix_c2_install_server: false # Set this or the one below to true or the role won't do anything!
    ludus_adaptix_c2_install_client: false
    ludus_adaptix_c2_profile_url: # Custom profile overrides must be YAML (v1.2 schema), not JSON
    ludus_adaptix_c2_profile_raw:
    ludus_adaptix_c2_server_args: # -debug can be used here
    ludus_adaptix_c2_go_version: 1.25.4 # v1.2 requires Go 1.25.4 (server and plugins must match)
    ludus_adaptix_c2_install_go_win7: true # Patched Go toolchain for Windows 7 gopher agents
    ludus_adaptix_c2_qt_version: 6.9.2 # Qt installed via aqtinstall for the GUI client
    # All options below are for the Adaptix GUI clients to connect to the server, not a c2 agent
    ludus_adaptix_c2_port: 4321
    ludus_adaptix_c2_endpoint: /endpoint
    ludus_adaptix_c2_password: pass
    ludus_adaptix_c2_generate_certificate: true
    ludus_adaptix_c2_common_name: localhost
    ludus_adaptix_c2_organization_name: Adaptix C2
    ludus_adaptix_c2_subject_alt_name_array: "DNS:localhost,DNS:127.0.0.1,DNS:::1"

## Dependencies

None.

## Example Playbook

```yaml
- hosts: adaptix_server_host
  roles:
    - ludus_adaptix_c2
  vars:
    ludus_adaptix_c2_install_server: true

- hosts: adaptix_client_host
  roles:
    - ludus_adaptix_c2
  vars:
    ludus_adaptix_c2_install_client: true    
```

## Example Ludus Range Config

```yaml
ludus:
  - vm_name: "{{ range_id }}-adaptix-server"
    hostname: "{{ range_id }}-adaptix"
    template: debian-12-x64-server-template
    vlan: 99
    ip_last_octet: 1
    ram_gb: 4
    cpus: 2
    linux: true
    roles:
      - ludus_adaptix_c2
    role_vars:
      ludus_adaptix_c2_install_server: true

  - vm_name: "{{ range_id }}-kali-1"
    hostname: "{{ range_id }}-kali-1"
    template: kali-x64-desktop-template
    vlan: 99
    ip_last_octet: 2
    ram_gb: 4
    cpus: 2
    linux: true
    roles:
      - ludus_adaptix_c2
    role_vars:
      ludus_adaptix_c2_install_client: true
```

## License

GPLv3

## Author Information

This is a forked role v.5 that was created by [Bad Sector Labs](https://github.com/badsectorlabs), for [Ludus](https://ludus.cloud/).
