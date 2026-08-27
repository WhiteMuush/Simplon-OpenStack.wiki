# References

Where the answers actually come from.

## OpenStack

- [DevStack](https://docs.openstack.org/devstack/latest/) install and `local.conf`
- [OpenStack client](https://docs.openstack.org/python-openstackclient/latest/) every command
- [clouds.yaml format](https://docs.openstack.org/openstacksdk/latest/user/config/configuration.html)
- [Neutron](https://docs.openstack.org/neutron/latest/) networks and security groups
- [Kolla-Ansible](https://docs.openstack.org/kolla-ansible/latest/) production deployment

## Terraform

- [OpenStack provider](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs)
- [azurerm provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)

## Ansible

- [Documentation](https://docs.ansible.com/ansible/latest/)
- [Becoming an unprivileged user](https://docs.ansible.com/ansible-core/devel/playbook_guide/playbooks_privilege_escalation.html#risks-of-becoming-an-unprivileged-user)
  explains why the `acl` package is installed on the target

## Azure

- [Virtual machines](https://learn.microsoft.com/azure/virtual-machines/) sizes and nested virtualization
- [Azure CLI](https://learn.microsoft.com/cli/azure/)

## The rest

- [k3s](https://docs.k3s.io/)
- [cloud-init](https://cloudinit.readthedocs.io/)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)

## What no document told us

Half of what this lab hit is in none of the pages above:

- The subscription policy came from the **error message**, which listed the
  allowed sizes
- The password breaking RabbitMQ came from a **Python traceback** buried in
  `stack.sh.log`
- The unreachable service catalog came from running **`openstack catalog list`**
  and reading the URLs

Reading a log and forming a hypothesis matters more than knowing the
documentation by heart. See [Troubleshooting](Troubleshooting) for the full
list.
