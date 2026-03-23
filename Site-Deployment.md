## Site deployment

The flowing instructions assume an Ubuntu based server, virtual machine, or WSL instance.

### Optional: firewall the system
If the server is directly facing the internet, as root (e.g. `sudo -s`) run:

```bash
ufw default deny incoming  # Block everything incoming
ufw default allow outgoing  # Allow everything outgoing
ufw allow OpenSSH  # Allow SSH to host machine
ufw allow 80/tcp  # Allow http
ufw allow 443/tcp  # Allow https
ufw allow 22001/tcp  # Allow SSH directly to backup containers
ufw allow 8080/tcp  # Optionally, direct debugging of webserver
ufw enable  # Enable firewall
```

### Install Prerequisites Tools

``` bash
# Basic tools
apt-get install python3 git rsync zstd
```
Then follow the appropriate instructions for installing docker, e.g. [for Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).

Then clone this repo to somewhere convenient (e.g. ./rw/app)

```bash
mkdir ./rw
git clone https://github.com/RopeWiki/app.git ./rw/app
```

### Create a Site Config

For each deployment of ropewiki there are number of settings which are defined in a `site_config` file. These are specific to the site (e.g. domain name, directory locations, etc) but importantly do not include secrets (e.g. passwords, keys, etc).

The name of the file will be used as part of the naming scheme of the containers, e.g. `dev` will become `dev-ropewiki_webserver-1`.

A standard location to keep all the external ropewiki data is helpful (logs, images, etc), for instanced `./rw/mount`. _We will be the assumed path for the rest of the instructions._

Copy an existing config, e.g. [dev.json](site_configs/dev.json) and modify it to suit your needs.


### Transfer site data

To restore the production site, you will require access to the backups, [documented here](https://github.com/RopeWiki/app/wiki/Backups).

#### Database restore
The database can be automatically restored from a compressed `.sql` file.

```bash
# Figure out which is the newest backup.
FILE=$(ssh backupreader@app.ropewiki.com -p 22001 ls backups | grep all-backup | sort | tail -n 1)

# Copy it locally
rsync -avz -e "ssh -p 22001" backupreader@app.ropewiki.com:backups/$FILE ./rw/mount/sql_backup_folder
```

#### Images restore
```bash
# Copy all images across (Note: this is over 70GB!).
rsync -avz -e "ssh -p 22001" backupreader@app.ropewiki.com:images/* ./rw/mount/images/
```

Note: there is a large 3GB file used to reserve disk space you can ignore/delete (`BALLAST_DELETE_IF_OUT_OF_SPACE`).


### Mandatory Secrets
There are four environment values which need to be set for the ropewiki deployment system to work.

It's helpful to create a small password script (e.g. `~/rw_passwords.sh`) to save them. They should not be checked into the repo.

```bash
#!/bin/bash
# These two can be custom when creating a new database, but must be set to the production values after a database restore.
export WG_DB_PASSWORD=<The password for the `ropewiki` DB user>
export RW_ROOT_DB_PASSWORD=<The password for the `root` DB user>

# These two need to be defined, but in a developer deployment use fake values to stop users receiving notifications.
export RW_SMTP_USERNAME=<The username for logging into the smtp relay>
export RW_SMTP_PASSWORD=<The password for logging into the smtp relay>
```

### Deploy site

1. Build the necessary images: `python3 deploy_tool.py <SITE_NAME> dc build`
1. Make password variables accessible in the terminal: `source ~/rw_passwords.sh`
1. Create an empty database using `python3 deploy_tool.py <SITE_NAME> create_db`
1. Restore content into database using `python3 deploy_tool.py <SITE_NAME> restore_db`
    1. Or, for a development deployment, create a minimal database using `python3 deploy_tool.py <SITE_NAME> restore_empty_db`
1. Bring site up with `python3 deploy_tool.py <SITE_NAME> start_site`
1. (Optional) Confirm that the webserver container is working, apart from the reverse proxy, by
   visiting `http://<hostname>:8080`
1. Confirm that the site is working via HTTP by visiting `http://<hostname>`
1. Enable TLS with `python3 deploy_tool.py <SITE_NAME> enable_tls`
    1. Note that the certs should be persisted in `${proxy_config_folder}/letsencrypt`; select option 1 to reinstall the
       existing cert if prompted
    1. Enable redirection (option 2) when prompted
    1. Verify success by visiting `https://<hostname>`
    1. Create cronjob to automatically update certificates
        1. From this working directory, run `python3 deploy_tool.py <SITE_NAME> add_cert_cronjob`
        1. To edit or delete crontabs, `crontab -e`