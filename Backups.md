

## Backups

Direct SSH access is provided to the backup manager at port 22001 for
the `backupreader` user for clients who possess the private key to any of the public keys listed
in [authorized_keys](backup_manager/pubkeys/authorized_keys).

### Database

In the backup manager, the `backupreader`'s home directory has a `backups` folder where complete backups of the database
will be created daily and named `all-backup-YYYY-MM-DD-HHMMSS.tar.gz`. An off-site backup client should connect to this
container and copy the latest `all-backup` file to back up the database.

### Images

In the backup manager, the `backupreader`'s home directory has a symlink to the `images` folder which contains most
of the file-based data uploaded to the site. An off-site backup client should connect to this container and
synchronize the full content of the `images` folder to back them up.
