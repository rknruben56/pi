# PI

Configuration setup for RaspberryPI to run home-based services

## Prerequisites

- [Ansible](https://docs.ansible.com)

```bash
brew install ansible
ansible --version
```

## Deployment

```bash
ansible -i inventory.ini pi -m ping                              # expect "pong"
ansible-playbook -i inventory.ini playbook.yml --check --diff    # preview
ansible-playbook -i inventory.ini playbook.yml                   # real run
```

## services

- [Docker](https://www.docker.com)
- [Unbound](https://nlnetlabs.nl/projects/unbound/about/)
- [Pi-hole](https://pi-hole.net)
- [Home Assistant](https://www.home-assistant.io)
- [Tailscale](https://tailscale.com)
