# Ansible

## Installation

### MASTER Installation

Install using virtualenv/pip as follows...
```bash
mkdir ansible
cd ansible
virtualenv venv
source ./venv/bin/activate
pip install ansible
```

Check successful install...
```bash
ansible --version
```

### NODE Pre-requisites

Nodes need ssh (sftp is used), and python...
```bash
sudo apt install python-minimal
```

## Basic Configuration

In directory `ansible/`...

File `ansible.cfg`...
```ini
[defaults]
inventory = hosts
remote_user = rconway
```

File `hosts` in `ini` format...
```ini
[all]
ubuntu-01
```
File `hosts` in `yaml` format...
```yaml
all:
  hosts:
    ubuntu-01:
      ansible_user: root
    ubuntu-02:
    ubuntu-03:
```

## Quick Check

Try a ping to check the setup is good...
```bash
ansible all -m ping
```
