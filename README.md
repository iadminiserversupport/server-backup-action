# Server Backup Action

Composite GitHub Action to back up a directory to a remote server over SSH using `rsync`.

## Usage

```yaml
- uses: iadminiserversupport/server-backup-action@main
  with:
    source_path: ./data
    remote_host: backup@example.com
    remote_path: /backups/app
    ssh_private_key: \${{ secrets.BACKUP_SSH_KEY }}
License
MIT
