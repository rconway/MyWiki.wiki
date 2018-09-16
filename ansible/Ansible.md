# Ansible

## Installation

Install using virtualenv/pip as follows...

```bash
mkdir ansible
cd ansible
virtualenv venv
source ./venv/bin/activate
pip install ansible
ansible --version
```

## Basic Configuration

In directory `ansible/`...

File `ansible.cfg`...
```ini
[defaults]
inventory = hosts
```

File `hosts`...
```ini
[all]
ubuntu-01
```
