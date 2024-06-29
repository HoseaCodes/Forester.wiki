On Amazon Linux, you can manage cron jobs similarly to other Linux distributions. Here’s how you can address the error and ensure `crontab` is available and properly configured:

### 1. Correct Command

First, ensure you are using the correct command to edit the root user's crontab:

```sh
sudo crontab -e
```

### 2. Verify Crontab Installation

If you encounter an error indicating that `crontab` is not found, you need to install the `cronie` package, which provides `cron` functionality on Amazon Linux.

#### Install Cron on Amazon Linux

1. **Update Package List**:

   ```sh
   sudo yum update
   ```

2. **Install the `cronie` Package**:

   ```sh
   sudo yum install cronie
   ```

3. **Start and Enable the `cron` Service**:

   After installing `cronie`, you need to start the `cron` service and enable it to start at boot:

   ```sh
   sudo systemctl start crond
   sudo systemctl enable crond
   ```

4. **Verify Installation**:

   Check the status of the `cron` service to ensure it is running:

   ```sh
   sudo systemctl status crond
   ```

### 3. Edit the Root User's Crontab

Once `cronie` is installed and the `crond` service is running, you can edit the root user's crontab:

```sh
sudo crontab -e
```

### Additional Crontab Commands

Here are some other useful `crontab` commands:

- **List the crontab for the current user**:
  ```sh
  crontab -l
  ```

- **List the crontab for the root user**:
  ```sh
  sudo crontab -l
  ```

- **Edit the crontab for the current user**:
  ```sh
  crontab -e
  ```

By following these steps, you should be able to edit the crontab for the root user on Amazon Linux without encountering the "command not found" error.