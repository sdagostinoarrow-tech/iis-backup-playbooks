# IIS Backup Playbooks

Ansible playbooks for automated infrastructure backup, designed to run from Ansible Automation Platform (AAP).

## Playbooks

| Playbook | Target | Description |
|----------|--------|-------------|
| `netapp_config_backup.yml` | NetApp ONTAP | Exports cluster, SVM, volume, network, iSCSI, export policy, snapshot policy, and aggregate configuration as JSON files |
| `netapp_snapshot_manage.yml` | NetApp ONTAP | Creates on-demand snapshots, lists existing snapshots, and cleans up old AAP-created snapshots by retention policy |
| `linux_vm_config_backup.yml` | Linux VMs | Collects system info, installed packages, enabled services, and key config files from Linux VMs |

## AAP Setup

These playbooks are intended to be used as a Git-backed Project in AAP:

- **SCM URL:** `https://github.com/sdagostinoarrow-tech/iis-backup-playbooks.git`
- **SCM Branch:** `main`
- **Update on Launch:** Enabled

### Required Collections

AAP execution environments need these collections installed (see `collections/requirements.yml`):

- `netapp.ontap` (>= 22.12.0)
- `community.general` (>= 9.0.0)
- `ansible.utils` (>= 4.0.0)

### Inventory Groups

| Group | Purpose |
|-------|---------|
| `netapp` | NetApp ONTAP storage systems |
| `linux_vms` | Linux VMs on OpenShift Virtualization |

### Credentials

| Credential | Type | Used By |
|------------|------|---------|
| NetApp ONTAP - FAS8700 | Machine | `netapp_config_backup.yml`, `netapp_snapshot_manage.yml` |
| Linux VM SSH Key | Machine | `linux_vm_config_backup.yml` |

## Snapshot Management Survey Variables

The `netapp_snapshot_manage.yml` playbook supports AAP Survey variables for interactive use:

| Variable | Options | Default | Description |
|----------|---------|---------|-------------|
| `survey_snapshot_action` | `create`, `list`, `cleanup` | `create` | What operation to perform |
| `survey_target_svm` | SVM name | (all SVMs) | Filter to a specific SVM |
| `survey_target_volume` | Volume name | (all volumes) | Filter to a specific volume |
| `survey_retention_days` | Integer | `7` | For cleanup: delete snapshots older than N days |

## Backup Output

Backups are saved to timestamped directories:

```
/tmp/netapp-backups/
  └── 20260401_140000/
      ├── MANIFEST.txt
      ├── cluster_nodes.json
      ├── network_interfaces.json
      ├── svms.json
      ├── volumes.json
      ├── export_policies.json
      ├── iscsi_services.json
      ├── snapshot_policies.json
      └── aggregates.json

/tmp/linux-vm-backups/
  └── 20260401_140000/
      └── web-vm-01/
          ├── MANIFEST.txt
          ├── system_info.txt
          ├── installed_packages.txt
          ├── enabled_services.txt
          └── configs.tar.gz
```
