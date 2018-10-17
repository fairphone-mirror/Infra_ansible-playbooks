# Ansible Playbooks

Be sure to init the submodule after cloning the repository:

    $ git submodule init && git submodule update

Further you need to clone the `ansible-playbooks-secrets` repository at the
same level as the `ansible playbooks` repository in your directory tree:

    $ git clone ssh://$USER@review.fairphone.software:29418/Infra/ansible-playbooks-secrets

To use the playbooks install the `ansible` package:

    $ sudo apt install ansible


## Hiccup server deployment

For deploying the Hiccup server, two machines will be configured: One for
the PosgreSQL database and another for the actual Hiccup API server.

To run the playbook execute:

    $ ansible-playbook hiccup-server.yaml \
        -i inventories/hiccup-server.ini \
        --ask-vault-pass


You can override all variables defined in `group_vars/hiccup-server.yml` and
`group_vars/hiccup-server-db.yml` by using command line arguments. For example,
if you would want to run the playbook but checkout Hiccup server code from
`<another-branch>` instead of the default `master` branch:

    $ ansible-playbook hiccup-server.yaml \
        -i inventories/hiccup-server.ini \
        --extra-vars "hiccup_server_revision=<another-branch>" \
        --ask-vault-pass


### Staging server

To deploy the Hiccup server in the container running on the staging server
`ag.fairphone.com`, use the staging inventory file:

    $ ansible-playbook hiccup-server.yaml \
        -i staging/inventories/hiccup-server.ini \
        --ask-vault-pass

### Testing

For testing purposes with virtual machines, a different
[inventory file](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html)
can be specified using the `-i` option when running the playbook. Examples for
inventory files for testing can be found in the `testing/inventories`
subdirectory.

To use the testing inventory execute:

    $ ansible-playbook hiccup-server.yaml \
        -i testing/inventories/hiccup-server.ini \
        --ask-vault-pass


The example testing configuration works for virtual machines which are
spun up using [vagrant](https://www.vagrantup.com/). They can be accessed
through forwarded ssh ports.
