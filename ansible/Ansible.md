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

```ansible.cfg
[defaults]
inventory = hosts
```

```hosts
[all]
ubuntu-01
```
