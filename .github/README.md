> [!NOTE]
> The "hybrid-cloud" aspect of this playbook has been deprecated and moved to the [cloud](https://github.com/cycneuramus/ansible-hybrid-cloud/tree/cloud) branch.

______________________________________________________________________

## Overview

This Ansible playbook provisions a group of bare-metal Debian Stable servers and deploys a container orchestration cluster. In this particular setup, the assumption on infrastructure is:

| **NODE** | **ROLE** | **DATACENTER** |
|---------- |------------------ |---------------- |
| apex | Manager / Worker | 1 |
| ambi | Manager / Worker | 1 |
| horreum | Manager / Worker | 1 |

### Features

- **Orchestration**: The cluster is orchestrated by [Nomad](https://www.nomadproject.io) with [Podman](https://podman.io/) as the container driver
- **Encryption**: Cluster nodes communicate exclusively over a private [Wireguard](https://www.wireguard.com/) mesh network
- **Security**: Reasonably hardened `ssh` config and unattended upgrades
- **Need-to-know**: Service ports (`HTTPS`, `IMAP`, `DoT`, etc.) are open on ingress nodes only; all requests get reverse-proxied to services over the encrypted mesh network
- **Distributed storage**: [JuiceFS](https://juicefs.com) (bring your own [backend](https://juicefs.com/docs/community/reference/how_to_set_up_object_storage/#supported-object-storage))

> [!CAUTION]
> This is a personalized setup, not a cookie-cutter playbook, so any use outside of the intended environment requires the appropriate adjustments to roles and variables.

______________________________________________________________________

## Usage

### Install dependencies

```sh
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

### Bootstrap a new host

A fresh host is only reachable as root. This playbook connects as `remote_user: root` and asks for the SSH password:

```sh
ansible-playbook -i inventory.yml bootstrap.yml --ask-pass
```

It creates `new_user`, uploads `~/.ssh/id_ed25519.pub` for both `new_user` and root, and supersedes any pre-existing user that holds the desired uid.

### Provision and deploy

```sh
ansible-playbook -i inventory.yml site.yml
```

### Upgrade

```sh
ansible-playbook -i inventory.yml upgrade.yml
```

> [!NOTE]
> The upgrade playbook assumes:
>
> - Nomad is the orchestrator
> - [`nmgr`](https://github.com/cycneuramus/nmgr) is installed server-side
