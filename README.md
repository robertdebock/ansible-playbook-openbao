# Ansible playbook for OpenBao

Installs a three-node [OpenBao](https://openbao.org) cluster with integrated
(raft) storage and TLS, then initializes and unseals it.

What the playbook does:

1. Installs OpenBao on every node (`openbao` group).
2. Creates a small CA and a certificate per node on the controller (`pki/`).
3. Configures OpenBao: raft storage, `retry_join` to all nodes, TLS listener on 8200/8201.
4. Initializes the first node (Shamir, 5 key shares, threshold 3) and unseals all nodes.

The unseal keys and the root token are written to `openbao-init.json` on the
controller. That is fine for a test cluster, not for anything real: use
PGP-encrypted keys (`pgp_keys`) or an auto-unseal mechanism there. `pki/` and
`openbao-init.json` are in `.gitignore`.

## Setup

Download the Ansible roles and collections:

```shell
ansible-galaxy install -r roles/requirements.yml
```

The state of the used roles:

|Role name|GitHub Action|GitLab CI|Version|
|---------|-------------|---------|-------|
|[bootstrap](https://galaxy.ansible.com/robertdebock/bootstrap)|[![github](https://github.com/robertdebock/ansible-role-bootstrap/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-bootstrap/actions)|[![gitlab](https://gitlab.com/robertdebock-iac/ansible-role-bootstrap/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-bootstrap)|[![version](https://img.shields.io/github/commits-since/robertdebock/ansible-role-bootstrap/latest.svg)](https://github.com/robertdebock/ansible-role-bootstrap/releases)|
|[openbao_repository](https://galaxy.ansible.com/robertdebock/openbao_repository)|[![github](https://github.com/robertdebock/ansible-role-openbao_repository/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-openbao_repository/actions)|[![gitlab](https://gitlab.com/robertdebock-iac/ansible-role-openbao_repository/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-openbao_repository)|[![version](https://img.shields.io/github/commits-since/robertdebock/ansible-role-openbao_repository/latest.svg)](https://github.com/robertdebock/ansible-role-openbao_repository/releases)|
|[openbao](https://galaxy.ansible.com/robertdebock/openbao)|[![github](https://github.com/robertdebock/ansible-role-openbao/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-openbao/actions)|[![gitlab](https://gitlab.com/robertdebock-iac/ansible-role-openbao/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-openbao)|[![version](https://img.shields.io/github/commits-since/robertdebock/ansible-role-openbao/latest.svg)](https://github.com/robertdebock/ansible-role-openbao/releases)|
|[openbao_server](https://galaxy.ansible.com/robertdebock/openbao_server)|[![github](https://github.com/robertdebock/ansible-role-openbao_server/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-openbao_server/actions)|[![gitlab](https://gitlab.com/robertdebock-iac/ansible-role-openbao_server/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-openbao_server)|[![version](https://img.shields.io/github/commits-since/robertdebock/ansible-role-openbao_server/latest.svg)](https://github.com/robertdebock/ansible-role-openbao_server/releases)|

## Testing

The test machines run on [OrbStack](https://orbstack.dev) (macOS), created with
the [robertdebock/orbstack](https://registry.terraform.io/providers/robertdebock/orbstack/latest)
Terraform provider: three nodes (`pb-openbao-node-01..03`) on Fedora 44.
`orbstack/` writes `inventory.yml`.

```shell
terraform -chdir=orbstack init
terraform -chdir=orbstack apply
ansible-playbook playbook.yml
ansible-playbook verify.yml
terraform -chdir=orbstack destroy
rm -rf pki openbao-init.json
```

`verify.yml` checks that every node is initialized and unsealed with exactly one
active node, that a secret written through each node can be read through every
node, and that all three nodes are raft voters with one leader.

Use the cluster from the Mac. OrbStack forwards the machines' ports to
`localhost` (`machines.forward_ports`), and the certificates include
`127.0.0.1`. With `network_bridge` enabled, the node IPs work too
(`terraform -chdir=orbstack output ip_addresses`).

```shell
export BAO_ADDR=https://127.0.0.1:8200
export BAO_CACERT="$PWD/pki/ca.crt"
export BAO_TOKEN="$(jq -r .root_token openbao-init.json)"
bao operator raft list-peers
```

The UI is at `https://127.0.0.1:8200/ui`.
