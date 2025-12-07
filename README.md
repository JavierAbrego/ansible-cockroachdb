# CockroachDB Ansible Playbook

This Ansible playbook installs and configures a CockroachDB cluster on three nodes.

## Prerequisites

- Ansible installed on your local machine
- SSH access to all nodes (10.30.0.2, 10.30.0.3, 10.30.0.4) as root user
- Public key authentication configured for root user on all nodes

## Inventory

The playbook is configured to install CockroachDB on:
- **node1**: 10.30.0.2
- **node2**: 10.30.0.3
- **node3**: 10.30.0.4

## Usage

1. **Test connectivity to all nodes:**
   ```bash
   ansible all -m ping
   ```

2. **Run the playbook:**
   ```bash
   ansible-playbook playbook.yml
   ```

3. **Run with verbose output:**
   ```bash
   ansible-playbook playbook.yml -v
   ```

## What the Playbook Does

1. Installs required system packages (wget, curl, tar)
2. Creates a dedicated `cockroach` user and group
3. Downloads and installs CockroachDB binary (v23.2.0)
4. Creates necessary directories for data and certificates
5. Generates TLS certificates for secure communication:
   - CA certificate (on node1)
   - Node certificates for each node
   - Client root certificate (on node1)
6. Configures systemd service for CockroachDB
7. Starts the CockroachDB cluster

## Configuration

The playbook uses the following default settings (can be modified in `playbook.yml`):

- **CockroachDB Version**: v25.4.1
- **Data Directory**: `/data`
- **Certificates Directory**: `/var/lib/cockroach/certs`
- **Listen Port**: 26257
- **HTTP Port**: 8080
- **User**: `cockroach`
- **Group**: `cockroach`

## Post-Installation

After the playbook completes successfully:

1. **Initialize the cluster** (run on node1):
   ```bash
   ssh root@10.30.0.2
   cockroach init --certs-dir=/var/lib/cockroach/certs --host=10.30.0.2
   ```

2. **Access the Admin UI:**
   Open your browser and navigate to:
   - http://10.30.0.2:8080
   - http://10.30.0.3:8080
   - http://10.30.0.4:8080

3. **Connect to the cluster:**
   ```bash
   cockroach sql --certs-dir=/var/lib/cockroach/certs --host=10.30.0.2
   ```

## Troubleshooting

- **Check service status:**
  ```bash
  ansible all -m shell -a "systemctl status cockroachdb"
  ```

- **View logs:**
  ```bash
  ansible all -m shell -a "journalctl -u cockroachdb -f"
  ```

- **Check if ports are listening:**
  ```bash
  ansible all -m shell -a "netstat -tlnp | grep -E '26257|8080'"
  ```

## Notes

- The playbook assumes all nodes are running Linux (Debian/Ubuntu or RedHat/CentOS)
- Certificates are generated on node1 and distributed to other nodes
- The cluster uses TLS encryption for all communication
- The service is configured to automatically restart on failure
