# 📦 Backup and Restore Files on a Linux Server Using Ansible
## 📌 Project Overview

This project demonstrates a real-world implementation of automated backup and restore operations on a Linux server using Ansible.
The solution simulates a production scenario where critical application data must be backed up, deleted due to failure, and reliably restored using infrastructure automation.

The project follows Ansible best practices, including inventory management, role-based structure, idempotent tasks, and secure SSH communication.

## 🏗️ Architecture

Ansible Control Node: Executes playbooks and manages automation.

Target Linux Server: Hosts application data and receives backup/restore operations.

Authentication: SSH key-based authentication.

Security:

Control node allows SSH access only from administrator IP.

Target node allows SSH access only from the control node security group.

## 📁 Project Structure
ansible-backup-restore/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   ├── backup.yml
│   └── restore.yml
├── roles/
│   └── backup_restore/
│       └── tasks/
│           └── main.yml
└── README.md

### ⚙️ Configuration Files
ansible.cfg

Defines the inventory location, SSH user, private key, and roles path.

Inventory (inventory/hosts.ini)

Hosts are grouped logically under linux_servers for scalability.

### 🔎 Pre-flight Validation

Before executing any automation, Ansible connectivity was verified using the ping module to confirm:

Inventory correctness

SSH access

Python availability on the target node

### Ansible Configuration Explanation

The `ansible.cfg` file was customized to simplify execution and follow best practices:

- `inventory`: Defines the default inventory file location to avoid repeated CLI flags.
- `remote_user`: Ensures consistent SSH user usage across playbooks.
- `private_key_file`: Specifies the SSH key used for secure authentication.
- `roles_path`: Allows Ansible to locate reusable roles from the project root.
- `host_key_checking = False`: Disabled to prevent interactive SSH prompts during automation runs.
- `retry_files_enabled = False`: Disabled to avoid generating unnecessary retry files, keeping the project workspace clean and predictable.


### 💾 Backup Process

Application data is stored in /opt/app-data

Backups are created as timestamped .tar.gz archives

Backups are stored securely in /opt/backups

The backup operation is implemented using the Ansible archive module to ensure consistency and reliability.


### 💥 Failure Simulation

To simulate a real-world failure scenario, the application data directory was deliberately removed from the target server before performing a restore operation.

### ♻️ Restore Process

The restore playbook dynamically discovers available backup archives on the managed node using the Ansible find module.
The most recent backup is selected and restored to its original location.

A safety check ensures the playbook fails gracefully if no backups are found.

## ✅ Verification

Successful restoration was confirmed by:

Verifying the existence of restored files

Confirming the integrity of restored data content

### 🧠 Challenges & Fixes 

During implementation, backup discovery initially failed due to control-node lookup limitations.
This was resolved by using the Ansible find module to locate backup archives directly on the managed node, ensuring reliable and production-safe restoration.

## 🎯 Conclusion

This project demonstrates practical DevOps and system administration skills, including:

Infrastructure automation with Ansible

Secure remote operations

Backup and disaster recovery workflows

Debugging and fixing real automation issues

The solution is production-relevant, repeatable, and fully verifiable.

### Below are screenshots of workflow:

![security-group-ansible-control](./img/01_aws_console_security_group_control.png)
![security-group-backup](./img/02-ansible-backup-security-group.png)
![ec2-instances-running](./img/03-ec2-instances-running.png)
![ssh-key-permissions](./img/04-ssh-key-permissions.png)
![ssh-to-control-node](./img/05-ssh-into-ansible-control-node.png)
![copy-target-key-to-control](./img/06-copy-target-key-to-control.png)
![target-key-permissions-on-control](./img/07-target-key-permission-on-control.png)
![control-to-target-ssh](./img/08-control-to-target-ssh.png)
![non-interactive-ssh-test](./img/09-non-interactive-ssh-test.png)
![project-directory-structure](./img/10-project-directory-structure.png)
![backup-role-tasks-defined](./img/11-backup-role-tasks-defined.png)
![ansible-config](./img/12-ansible-config.png)
![inventory-file](./img/13-inventory-file.png)
![sample-data-created](./img/14-sample-data-created.png)
![backup-playbook](./img/15-backup-playbook.png)
![restore-playbook-defined](./img/16-restore-playbook-defined.png)
![ansible-ping-success](./img/17-ansible-ping-success.png)
![backup-playbook-success](./img/18-backup-playbook-success.png)
![backup-file-verification](./img/19-backup-file-verification.png)
![restore-playbook-defined](./img/20-restore-playbook-defined.png)
![restore-playbook-success](./img/21-restore-playbook-success.png)
![restore-file-location-disovered](./img/22-restore-file-location-discovered.png)
![restore-data-content-verified](./img/23-restored-data-content-verified.png)
![restore-destination-corrected](./img/24-restore-destination-corrected.png)
![restored-playbook-success](./img/25-restore-playbook-success-final.png)
![final-restored-data-verification](./img/26-final-restored-data-verification.png)
![restored-idempotency](./img/27-restore-idempotency.png)
![ansible-verification](./img/28-ansible-version.png)