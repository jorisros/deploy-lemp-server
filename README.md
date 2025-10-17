# LEMP Stack Deployment with Ansible

Automated deployment of a LEMP stack (Linux, Nginx, MariaDB, PHP 8.4) with SSL support via Let's Encrypt and a ready-to-use deploy structure.

## Prerequisites

- Debian 13 server with root access
- Ansible installed on your local machine
- SSH key-based authentication to your server
- A domain name pointing to your server's IP address

## Quick Start

### 1. Prepare Your Inventory

Create `inventory.ini`:

```ini
[servers]
poc.organiseyou.com ansible_user=root server_name=poc.organiseyou.com
```

Replace `poc.organiseyou.com` with your actual domain and IP/hostname.

### 2. Deploy the LEMP Stack

```bash
ansible-playbook -i inventory.ini lemp_playbook.yml
```

This will:
- Install and configure Nginx
- Install PHP 8.4 with essential extensions
- Install MariaDB database server
- Set up SSL certificate with Let's Encrypt
- Configure automatic HTTPS redirect
- Create a test `phpinfo()` page at `/var/www/html/index.php`

### 3. Set Up Deploy Structure (Optional)

If you want to use the deploy user and release structure:

```bash
ansible-playbook -i inventory.ini deploy_setup.yml
```

This creates:
- A `deploy` user for managing deployments
- Directory structure for versioned releases
- Shared directories for logs, config, and storage
- Nginx configured to serve from the active release

### 4. Configure SSH Access for Deploy User

After running `deploy_setup.yml`, add your SSH key:

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub deploy@poc.organiseyou.com
```

## Project Structure

### LEMP Playbook Files

- `lemp_playbook.yml` - Main LEMP stack installation and configuration
- `deploy_setup.yml` - Deploy user and release structure setup
- `inventory.ini` - Ansible inventory with server configuration

### Server Directory Structure (Post-Deployment)

```
/var/www/
├── html/              (default web root with phpinfo)
└── apps/              (if using deploy structure)
    ├── releases/      (versioned application releases)
    ├── shared/        (shared files across releases)
    │   ├── logs/
    │   ├── config/
    │   └── storage/
    └── current → releases/YYYYMMDD_HHMMSS/  (symlink to active release)
```

## Deployment Workflow

### Uploading Your Application

1. Create a tarball of your application:
   ```bash
   tar -czf myapp-v1.0.0.tar.gz -C /path/to/app .
   ```

2. Upload to the releases directory:
   ```bash
   scp myapp-v1.0.0.tar.gz deploy@poc.organiseyou.com:/var/www/apps/releases/
   ```

3. Extract and activate (via SSH):
   ```bash
   ssh deploy@poc.organiseyou.com
   cd /var/www/apps/releases
   tar -xzf myapp-v1.0.0.tar.gz -d myapp-v1.0.0/
   cd /var/www/apps
   ln -sfn releases/myapp-v1.0.0 current
   ```

4. Restart services:
   ```bash
   sudo systemctl restart php8.4-fpm
   sudo systemctl restart nginx
   ```

## Configuration

### Variables in `inventory.ini`

- `ansible_user` - SSH user (usually `root`)
- `server_name` - Your domain name

### Variables in Playbooks

**LEMP Playbook:**
- `php_version` - PHP version (default: 8.4)
- `nginx_user` - Web server user (default: www-data)

**Deploy Setup:**
- `deploy_user` - Deploy username (default: deploy)
- `app_root` - Application root directory (default: /var/www/apps)

## Verification

After deployment, verify everything is working:

1. **Check phpinfo:**
   ```bash
   curl https://poc.organiseyou.com
   ```
   You should see PHP information in the output.

2. **Check Nginx:**
   ```bash
   sudo systemctl status nginx
   ```

3. **Check PHP-FPM:**
   ```bash
   sudo systemctl status php8.4-fpm
   ```

4. **Check MariaDB:**
   ```bash
   sudo systemctl status mariadb
   ```

5. **Check SSL Certificate:**
   ```bash
   sudo certbot certificates
   ```

## Database Access

MariaDB is installed and running. To connect:

```bash
mysql -u root
```

Create a new database and user for your application:

```sql
CREATE DATABASE myapp;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON myapp.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
```

## SSL/TLS Management

### Renew Certificate Manually

```bash
sudo certbot renew
```

### View Certificate Info

```bash
sudo certbot certificates
```

Automatic renewal is handled by the `certbot.timer` systemd service.

## Troubleshooting

### Certbot Fails During Playbook

Ensure your domain DNS is correctly pointing to your server IP before running the playbook.

### Can't Connect via SSH as Deploy User

Verify SSH key is added:
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub deploy@poc.organiseyou.com
```

### Nginx Not Serving PHP Files

Check PHP-FPM socket exists:
```bash
ls -la /run/php/php8.4-fpm.sock
```

### Permission Denied Errors

Ensure www-data user can read your application files:
```bash
chown -R deploy:www-data /var/www/apps/current
chmod -R 755 /var/www/apps/current
```

## Maintenance

### View Logs

- Nginx: `/var/log/nginx/`
- PHP-FPM: `/var/log/php8.4-fpm.log`
- MariaDB: `/var/log/mysql/`

### Update System

```bash
sudo apt update && sudo apt upgrade
```

### Restart Services

```bash
sudo systemctl restart nginx
sudo systemctl restart php8.4-fpm
sudo systemctl restart mariadb
```

## Security Notes

- The playbook installs SSL/TLS with Let's Encrypt and forces HTTPS
- MariaDB runs locally and is not exposed to the network by default
- The `deploy` user has limited sudo permissions
- SSH key-based authentication is recommended over passwords

## Support

For issues with:
- **Ansible** - Check [Ansible Documentation](https://docs.ansible.com/)
- **Nginx** - Check [Nginx Documentation](https://nginx.org/en/docs/)
- **PHP** - Check [PHP Documentation](https://www.php.net/docs.php)
- **MariaDB** - Check [MariaDB Documentation](https://mariadb.com/kb/en/documentation/)

## License

Use freely for your projects
