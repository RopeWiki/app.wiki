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

### Prerequisites tools

``` bash
# Basic tools
apt-get install python3 git
```
Then follow the appropriate instructions for installing docker, e.g. [for Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).

Then clone this repo to somewhere convenient (e.g. ./rw)

```bash
git clone https://github.com/RopeWiki/app.git ./rw
```

### Define site to be deployed

For each deployment of ropewiki, there are number of settings which are defined in a `site_config` file. This are specific to the site, but importantly do not include secrets (passwords, keys, etc).


1. Ensure that there is a .json file in [site_configs](site_configs) corresponding to the site to be deployed
1. Create a new .json file, modeled after [dev.json](site_configs/dev.json), if necessary
    1. Create a folder that will hold persistent mount data (perhaps `/rw/mount`) and define folders relative to that
       folder
1. SITE_NAME is the name of the .json file without extension (e.g., example.json implies a SITE_NAME of `example`)

### Transfer site data

1. Get latest SQL backup
    1. If transferring from an old server, run `python3 deploy_tool.py <SITE_NAME> get_sql_backup_legacy`
1. Get `images` folder
    1. If transferring from an old server, run `python3 deploy_tool.py <SITE_NAME> get_images_legacy`
1. Create a shortcut to declare passwords: create `~/rw_passwords.sh` (or another location) with content like:
```shell
#!/bin/bash
# These are the mandatory environment variables needed to start a copy of the site
export WG_DB_PASSWORD=<The password for the `ropewiki` DB user>
export RW_ROOT_DB_PASSWORD=<The password for the `root` DB user>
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