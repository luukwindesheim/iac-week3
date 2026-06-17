----- Output opdracht 1

student@DESKTOP-1NUD89T:\~/ansible-lab$ ansible all -m ansible.builtin.ping

\[WARNING]: Host 'database-server1' is using the discovered Python interpreter at '/usr/bin/python3.12', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.19/reference\_appendices/interpreter\_discovery.html for more information.

database-server1 | SUCCESS => {

&#x20;   "ansible\_facts": {

&#x20;       "discovered\_interpreter\_python": "/usr/bin/python3.12"

&#x20;   },

&#x20;   "changed": false,

&#x20;   "ping": "pong"

}

\[WARNING]: Host 'web-server2' is using the discovered Python interpreter at '/usr/bin/python3.12', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.19/reference\_appendices/interpreter\_discovery.html for more information.

web-server2 | SUCCESS => {

&#x20;   "ansible\_facts": {

&#x20;       "discovered\_interpreter\_python": "/usr/bin/python3.12"

&#x20;   },

&#x20;   "changed": false,

&#x20;   "ping": "pong"

}

\[WARNING]: Host 'web-server1' is using the discovered Python interpreter at '/usr/bin/python3.12', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.19/reference\_appendices/interpreter\_discovery.html for more information.

web-server1 | SUCCESS => {

&#x20;   "ansible\_facts": {

&#x20;       "discovered\_interpreter\_python": "/usr/bin/python3.12"

&#x20;   },

&#x20;   "changed": false,

&#x20;   "ping": "pong"

}

student@DESKTOP-1NUD89T:\~/ansible-lab$


----- Output opdracht 3

## Opdracht 3 – Meerdere groepen in één draaiboek

Playbook uitvoeren:

```bash
ansible-playbook playbooks/03_multi_group.yml
```

Dit playbook configureert meerdere groepen in één draaiboek:

- `app`: installeert chrony en start/enabled de service.
- `db`: installeert curl.