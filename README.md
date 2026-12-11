# Linux Hands-on: Beginner to Practical Administration

A practical Linux learning guide covering essential commands, file management, users and groups, permissions, processes, services, environment variables, archives, cron jobs, the Linux filesystem, and Nginx.

These notes are based on hands-on practice and are intended for quick revision and future reference.

---

## Table of Contents

1. [Basic Linux Commands](#1-basic-linux-commands)
2. [Creating and Managing Users](#2-creating-and-managing-users)
3. [Package Management with APT](#3-package-management-with-apt)
4. [Groups and File Permissions](#4-groups-and-file-permissions)
5. [Processes and Process Management](#5-processes-and-process-management)
6. [Managing Linux Services with systemd](#6-managing-linux-services-with-systemd)
7. [Environment Variables, PATH, and Bashrc](#7-environment-variables-path-and-bashrc)
8. [Archives and Compression](#8-archives-and-compression)
9. [Cron Jobs: Task Scheduling](#9-cron-jobs-task-scheduling)
10. [Understanding the Linux Filesystem](#10-understanding-the-linux-filesystem)
11. [Understanding and Configuring Nginx](#11-understanding-and-configuring-nginx)
12. [File Transfer Using FileZilla](#12-file-transfer-using-filezilla)
13. [Quick Revision Cheat Sheet](#13-quick-revision-cheat-sheet)

---

# 1. Basic Linux Commands

Linux commands are used to interact with the operating system through a terminal.

### 1.1 Navigation Commands

| Command | Description |
|---|---|
| `pwd` | Print the current working directory |
| `ls` | List files and directories |
| `ls -l` | Display detailed file information |
| `ls -a` | Show hidden files |
| `ls -la` | Show all files with details |
| `ls -lh` | Show file sizes in human-readable format |
| `ls -1` | Display one item per line |
| `ls -lt` | Sort files by modification time |
| `ls -lart` | Show all files, sorted by time in reverse order |
| `cd directory` | Navigate into a directory |
| `cd ..` | Move one directory up |
| `cd ../..` | Move two directories up |
| `cd ~` | Navigate to the current user's home directory |
| `cd /` | Navigate to the root directory |
| `cd -` | Return to the previous directory |

**Understanding relative and absolute paths**

- Absolute path: Starts from the root directory `/`.
- Relative path: Starts from the current working directory.

Example:

```bash
cd /home/aman
cd ../
cd ../../
cd ~/Documents
```

### 1.2 Creating Files and Directories

| Command | Description |
|---|---|
| `mkdir temp` | Create a directory |
| `mkdir -p my/folder/one` | Create nested directories |
| `touch 1.txt` | Create an empty file |
| `vim 1.txt` | Open a file using Vim |
| `cp 1.txt /root/aman.txt` | Copy a file |
| `mv 1.txt 2.txt` | Rename or move a file |
| `rm 1.txt` | Delete a file |
| `rmdir temp` | Delete an empty directory |
| `rm -r temp` | Delete a directory recursively |
| `rm -rf temp` | Forcefully delete a directory and its contents |

Example:

```bash
mkdir temp
cd temp

mkdir -p my/folder/one

touch 1.txt
vim 1.txt

cp 1.txt /root/aman.txt

cd /root
cat aman.txt
```

**Important:** `rm -rf` is dangerous because it deletes files recursively without asking for confirmation. Always verify the target path before running it.

### 1.3 Reading Files

| Command | Description |
|---|---|
| `cat file.txt` | Display file contents |
| `cat -n file.txt` | Display contents with line numbers |
| `less file.txt` | Read large files page by page |
| `head file.txt` | Display the first 10 lines |
| `tail file.txt` | Display the last 10 lines |
| `tail -f file.log` | Follow a file as new content is added |

Useful `less` shortcuts:

- `Space`: Next page
- `b`: Previous page
- `/word`: Search for a word
- `q`: Quit

### 1.4 Other Useful Commands

```bash
clear       # Clear terminal screen
history     # Display previously executed commands
whoami      # Display current username
echo "Hello" # Print text
```

---

# 2. Creating and Managing Users

Linux is a multi-user operating system. Multiple users can work on the same machine with different permissions.

### 2.1 Check Current User

```bash
whoami
```

Displays the username of the currently logged-in user.

### 2.2 Create a New User

```bash
sudo adduser aman1
```

Creates a new user and interactively asks for a password and optional user details.

Another command:

```bash
sudo useradd -m rohan
```

Creates a user named `rohan`.

- `useradd`: Creates a user.
- `-m`: Creates the user's home directory.

Set or change the password:

```bash
sudo passwd rohan
```

### 2.3 Switch Between Users

```bash
su - aman1
```

Switches to the `aman1` user.

The `-` option loads the target user's login environment, including their home directory.

Return to the previous user:

```bash
exit
```

### 2.4 Give a User Sudo Privileges

By default, a newly created user may not have permission to execute administrative commands using `sudo`.

Add the user to the sudo group:

```bash
sudo usermod -aG sudo aman1
```

Explanation:

- `usermod`: Modify an existing user.
- `-a`: Append the user to supplementary groups.
- `-G`: Specify supplementary groups.
- `sudo`: Group that provides administrative privileges on Ubuntu/Debian.

Verify:

```bash
groups aman1
```

Switch to the user and test:

```bash
su - aman1
sudo apt update
```

**Important:** Always use `-aG` when adding a supplementary group. Using `-G` without `-a` can replace the user's existing supplementary group memberships.

---

# 3. Package Management with APT

APT (Advanced Package Tool) is used to install, update, upgrade, and remove software packages on Debian-based Linux distributions such as Ubuntu.

### 3.1 Update Package Information

```bash
sudo apt update
```

Downloads the latest package information from configured repositories.

It does not upgrade installed software.

### 3.2 Upgrade Installed Packages

```bash
sudo apt upgrade
```

Upgrades installed packages to newer available versions.

### 3.3 Install Packages

```bash
sudo apt install nginx
sudo apt install apache2

sudo apt install curl git python3
```

### 3.4 Remove Packages

```bash
sudo apt remove apache2
```

Removes the package but generally leaves its configuration files.

For complete package removal:

```bash
sudo apt purge apache2
```

Remove unused dependencies:

```bash
sudo apt autoremove
```

### 3.5 Get Package Information

```bash
sudo apt show nginx
```

Displays information such as package version, dependencies, description, and size.

List installed packages:

```bash
apt list --installed
```

### Important Difference

| Command | Purpose |
|---|---|
| `apt update` | Refresh package information |
| `apt upgrade` | Upgrade installed packages |
| `apt install` | Install a package |
| `apt remove` | Remove software, retain configuration |
| `apt purge` | Remove software and package configuration |
| `apt autoremove` | Remove unused dependencies |
| `apt show` | Display package information |

---

# 4. Groups and File Permissions

Linux uses users and groups to control access to files and directories.

A file or directory has three permission categories:

1. Owner (User)
2. Group
3. Others

### 4.1 Create Groups and Users

Create a group:

```bash
sudo groupadd developers
```

Create users:

```bash
sudo useradd -m rohan
sudo useradd -m mohan
```

Set passwords:

```bash
sudo passwd rohan
sudo passwd mohan
```

Navigate to the home directory:

```bash
cd /home
ls
```

### 4.2 Add Users to a Group

```bash
sudo usermod -aG developers rohan
sudo usermod -aG developers mohan
```

Check group membership:

```bash
groups rohan
groups mohan
```

Display the groups of the current user:

```bash
groups
```

### 4.3 Understanding File Permissions

Run:

```bash
ls -l
```

Example output:

```text
drwxr-x--- 16 aman aman 4096 Dec 11 10:00 devs
```

Let's understand the permission string:

```text
d rwx r-x ---
│  │   │   │
│  │   │   └── Others
│  │   └────── Group
│  └────────── Owner
└───────────── File type
```

The first character indicates the file type:

- `d`: Directory
- `-`: Regular file
- `l`: Symbolic link

The next nine characters represent permissions.

| Permission | Meaning | Value |
|---|---|---|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |
| `-` | No permission | 0 |

For example:

```text
drwxr-x---
```

- Owner: `rwx` = Read, Write, Execute
- Group: `r-x` = Read, Execute
- Others: `---` = No permissions

**Directory permissions are slightly different:**

- Read (`r`): List directory contents.
- Write (`w`): Create, delete, or rename directory entries.
- Execute (`x`): Enter/traverse the directory and access entries when otherwise permitted.

### 4.4 Change Ownership

Create a directory:

```bash
cd /home/aman
mkdir devs
```

Change the owner:

```bash
sudo chown rohan devs
```

Change the group:

```bash
sudo chgrp developers devs
```

Change both owner and group together:

```bash
sudo chown rohan:developers devs
```

Check the result:

```bash
ls -l
```

### 4.5 Change Permissions Using Symbolic Mode

**Give write permission to the group:**

```bash
chmod g+w devs
```

**Give write permission to the owner:**

```bash
chmod u+w devs
```

**Give execute permission to others:**

```bash
chmod o+x devs
```

Permission categories:

| Symbol | Meaning |
|---|---|
| `u` | User/Owner |
| `g` | Group |
| `o` | Others |
| `a` | All |

Permission operators:

| Operator | Meaning |
|---|---|
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permission |

Give write permission to everyone:

```bash
chmod a+w devs
```

Remove write permission from everyone:

```bash
chmod a-w devs
```

### 4.6 Change Permissions Using Numeric Mode

Each permission has a numeric value:

```text
r = 4
w = 2
x = 1
```

Add the values together:

| Permission | Calculation | Value |
|---|---|---|
| `---` | 0 | 0 |
| `--x` | 1 | 1 |
| `-w-` | 2 | 2 |
| `-wx` | 2 + 1 | 3 |
| `r--` | 4 | 4 |
| `r-x` | 4 + 1 | 5 |
| `rw-` | 4 + 2 | 6 |
| `rwx` | 4 + 2 + 1 | 7 |

Syntax:

```bash
chmod XYZ directory
```

- X = Owner permissions
- Y = Group permissions
- Z = Others permissions

Example:

```bash
chmod 755 devs
```

Result:

```text
rwxr-xr-x
```

Your original example:

```bash
chmod 435 devs
```

Results in:

```text
r--wx-r-x
```

| Category | Value | Permission |
|---|---:|---|
| Owner | 4 | Read |
| Group | 3 | Write + Execute |
| Others | 5 | Read + Execute |

### Quick Permission Reference

| Command | Permission |
|---|---|
| `chmod 777 file` | Everyone has full permissions |
| `chmod 755 file` | Owner full, others read and execute |
| `chmod 700 file` | Only owner has full permissions |
| `chmod 644 file` | Owner read/write, others read-only |
| `chmod 600 file` | Owner read/write only |

Avoid `777` unless there is a specific reason to allow everyone full access.

---

# 5. Processes and Process Management

A process is a running instance of a program.

Linux assigns a unique Process ID (PID) to every process.

### 5.1 View Running Processes

```bash
ps
```

Displays processes associated with the current terminal.

```bash
ps aux
```

Displays detailed information about running processes across the system.

```bash
ps aux | grep nginx
```

Searches for processes related to Nginx.

### 5.2 Monitor Processes

```bash
top
```

Displays real-time system and process information, including:

- CPU usage
- Memory usage
- Process IDs
- Running processes
- System load

Install an alternative:

```bash
sudo apt install htop
```

Run:

```bash
htop
```

`htop` provides an interactive and user-friendly process monitoring interface.

### 5.3 Stop a Process

Terminate a process using its PID:

```bash
kill 30414
```

By default, `kill` sends SIGTERM (15), which allows the process to shut down gracefully.

Forcefully terminate:

```bash
kill -9 31948
```

This sends SIGKILL (9).

**Note:** SIGKILL should be used only when normal termination does not work.

Find Python processes:

```bash
ps aux | grep python
```

Terminate processes by name:

```bash
pkill python
```

Be careful: this may terminate multiple matching Python processes.

### 5.4 Run Processes in the Background

```bash
python3 main.py &
```

The `&` operator runs a process in the background.

Useful commands:

```bash
jobs       # Show background jobs in the current shell
fg         # Bring a job to the foreground
bg         # Resume a suspended job in the background
```

---

# 6. Managing Linux Services with systemd

A service is a background process that provides functionality to the operating system or other applications.

Examples:

- Nginx
- Apache
- SSH
- Cron
- Docker

Linux commonly uses systemd to manage services.

### 6.1 Check Service Status

```bash
systemctl status nginx
```

Displays whether the Nginx service is active, inactive, or failed.

### 6.2 Start, Stop, and Restart Services

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
```

| Command | Purpose |
|---|---|
| `start` | Start a service |
| `stop` | Stop a service |
| `restart` | Stop and start a service |
| `reload` | Reload configuration without a full restart |
| `status` | Check service status |

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 6.3 Enable and Disable Services

Enable a service at system boot:

```bash
sudo systemctl enable nginx
```

Disable automatic startup:

```bash
sudo systemctl disable nginx
```

**Important difference:**

- `start`: Starts the service now.
- `enable`: Configures the service to start automatically at boot.
- `stop`: Stops the service now.
- `disable`: Prevents automatic startup at boot.

These operations are independent.

---

# 7. Environment Variables, PATH, and Bashrc

Environment variables store information that programs and processes can access.

They are commonly used for:

- Configuration
- Application settings
- Executable paths
- Credentials and secrets
- Runtime environments

### 7.1 Display Environment Variables

```bash
echo $HOME
echo $USER
echo $PATH
printenv
```

Difference:

```bash
echo $HOME
```

Prints the value of the HOME variable.

```bash
echo HOME
```

Prints the literal text `HOME`.

### 7.2 Create Variables

Create a shell variable:

```bash
name="AMAN"
echo $name
```

Important: Do not put spaces around `=` when assigning a shell variable.

Export an environment variable:

```bash
export friend="ROHAN"
echo $friend
```

Difference:

- Normal shell variables are available in the current shell.
- Exported variables are also inherited by child processes.

### 7.3 Understanding PATH

`PATH` is an environment variable containing directories where Linux searches for executable commands.

Display PATH:

```bash
echo $PATH
```

Find the location of an executable:

```bash
which ls
which python3
```

### 7.4 Create and Execute a Shell Script

Create a script:

```bash
vim aman.sh
```

Example content:

```bash
#!/bin/bash

echo "Hello Aman"
echo "Welcome to Linux"
```

Make it executable:

```bash
chmod +x aman.sh
```

Execute:

```bash
./aman.sh
```

Why does this work?

- `./` means the current directory.
- Linux does not normally search the current directory when executing commands by name.
- `chmod +x` adds execute permission.

Running this directly may fail:

```bash
aman.sh
```

Because the current directory is not normally included in PATH.

### 7.5 Add a Custom Directory to PATH

Move the script:

```bash
sudo mv aman.sh /home/aman/devs/aman.sh
```

Add the directory to PATH:

```bash
export PATH="$PATH:/home/aman/devs"
```

Now execute:

```bash
aman.sh
```

Check its location:

```bash
which aman.sh
```

**Important:** This export is temporary. It is available only in the current shell and its child processes.

### 7.6 Understanding .bashrc

`.bashrc` is a shell configuration file that is generally loaded when an interactive non-login Bash shell starts.

Open it:

```bash
vim ~/.bashrc
```

Add:

```bash
export friend="ROHAN"
export PATH="$PATH:/home/aman/devs"
```

Reload the configuration:

```bash
source ~/.bashrc
```

Check:

```bash
echo $friend
echo $PATH
aman.sh
```

Now these settings will normally be available in new interactive Bash sessions.

**Important:** `.bashrc` is Bash-specific. Other shells, such as Zsh, use different configuration files.

---

# 8. Archives and Compression

Archiving and compression are common operations in Linux, especially when transferring files, creating backups, and managing deployments.

### 8.1 Archiving with TAR

**Archiving:** Combining multiple files and directories into a single container file.

Create a sample directory:

```bash
mkdir python
cd python

touch main.py log.log
mkdir statics templates

cd ..
```

Create a TAR archive:

```bash
tar -cf python.tar python/
```

Explanation:

- `tar`: Archive utility.
- `-c`: Create archive.
- `-f`: Specify archive filename.

### 8.2 List Archive Contents

```bash
tar -tf python.tar
```

- `-t`: List archive contents.
- `-f`: Specify archive file.

### 8.3 Extract TAR Archive

```bash
tar -xf python.tar
```

- `-x`: Extract archive.
- `-f`: Specify archive filename.

Verbose mode:

```bash
tar -xvf python.tar
```

The `-v` option displays files while extracting.

To create an archive in verbose mode:

```bash
tar -cvf python.tar python/
```

### 8.4 Compression with GZIP

Compress the TAR file:

```bash
gzip python.tar
```

Creates:

```text
python.tar.gz
```

Decompress:

```bash
gunzip python.tar.gz
```

This restores `python.tar`.

### 8.5 ZIP and UNZIP

Create a ZIP archive:

```bash
zip -r python.zip python/
```

- `zip`: Create ZIP archive.
- `-r`: Include directories and their contents recursively.

Extract:

```bash
unzip python.zip
```

List ZIP contents:

```bash
unzip -l python.zip
```

### 8.6 Difference Between Archiving and Compression

| Concept | Explanation |
|---|---|
| Archiving | Combines multiple files into one container |
| Compression | Reduces the size of data |
| TAR | Primarily archives files; does not compress by itself |
| GZIP | Compresses files |
| ZIP | Supports both archiving and compression |

Common formats:

| Format | Purpose |
|---|---|
| `.tar` | Archiving |
| `.gz` | Compression |
| `.tar.gz` | TAR archive + GZIP compression |
| `.zip` | Archiving + compression |

Create a compressed TAR archive directly:

```bash
tar -czvf python.tar.gz python/
```

Extract it:

```bash
tar -xzvf python.tar.gz
```

Flags:

- `c`: Create
- `x`: Extract
- `z`: GZIP compression
- `v`: Verbose
- `f`: Archive filename

---

# 9. Cron Jobs: Task Scheduling

Cron is a Linux utility used to execute commands or scripts automatically at scheduled intervals.

Examples:

- Run a backup every day.
- Execute a Python script every minute.
- Clean temporary files periodically.
- Generate reports automatically.

### 9.1 Check Cron Service

```bash
sudo systemctl status cron
```

Start:

```bash
sudo systemctl start cron
```

Stop:

```bash
sudo systemctl stop cron
```

Restart:

```bash
sudo systemctl restart cron
```

### 9.2 Create a Python Script

Create `main.py`:

```python
from datetime import datetime

currtime = datetime.now().strftime("%H:%M:%S")

with open("/home/aman/time.txt", "w") as file:
    file.write(currtime)
```

This script:

1. Gets the current system time.
2. Formats it as hours, minutes, and seconds.
3. Writes the result into `time.txt`.

### 9.3 Configure a Cron Job

Open the current user's crontab:

```bash
crontab -e
```

Cron syntax:

```text
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of week (0-7)
│ │ │ └──── Month (1-12)
│ │ └────── Day of month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

Example:

```bash
* * * * * /usr/bin/python3 /home/aman/main.py
```

This executes the Python script every minute.

### 9.4 Common Cron Examples

| Cron Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour |
| `0 9 * * *` | Every day at 9 AM |
| `0 0 * * *` | Every day at midnight |
| `0 9 * * 1` | Every Monday at 9 AM |
| `0 0 1 * *` | First day of every month |

Check scheduled jobs:

```bash
crontab -l
```

Remove all current user's cron jobs:

```bash
crontab -r
```

Verify the script output:

```bash
cat /home/aman/time.txt
```

### 9.5 Important Cron Notes

Cron jobs run with a limited environment.

Therefore:

- Prefer absolute paths for executables.
- Use absolute paths for scripts and files.
- Ensure the user running the cron job has the required permissions.
- Redirect output to a log file when debugging.

Example:

```bash
* * * * * /usr/bin/python3 /home/aman/main.py >> /home/aman/cron.log 2>&1
```

Useful reference: https://crontab.guru/

---

# 10. Understanding the Linux Filesystem

Linux uses a hierarchical filesystem structure.

Unlike Windows, Linux does not organize files using separate drive letters such as C: or D:.

Everything starts from the root directory `/`.

### 10.1 Root Directory

```bash
cd /
pwd
ls
```

The `/` directory is the top-level directory of the Linux filesystem.

**Important:** Do not confuse `/` with `/root` or `/home`.

- `/`: Root of the entire filesystem.
- `/root`: Home directory of the root user.
- `/home`: Contains regular users' home directories.
- `~`: Shortcut to the current user's home directory.

### 10.2 Important Linux Directories

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | Regular users' home directories |
| `/root` | Root user's home directory |
| `/etc` | System and application configuration files |
| `/var` | Variable data such as logs, caches, and application data |
| `/usr` | User-space applications, libraries, and utilities |
| `/bin` | Essential user command binaries; often linked to `/usr/bin` |
| `/sbin` | System administration binaries; often linked to `/usr/sbin` |
| `/tmp` | Temporary files |
| `/opt` | Optional third-party application software |
| `/dev` | Device files |
| `/proc` | Virtual filesystem containing process and kernel information |
| `/sys` | Kernel and device information |
| `/boot` | Bootloader and kernel-related files |
| `/mnt` | Temporary mount points |
| `/media` | Mount points for removable media |

### 10.3 Explore Important Directories

Navigate to `/etc`:

```bash
cd /etc
ls
```

Read the hosts file:

```bash
cat /etc/hosts
```

Display the last lines:

```bash
tail /etc/hosts
```

Navigate to `/var`:

```bash
cd /var
ls
```

Navigate to `/usr`:

```bash
cd /usr
which python3
```

Navigate to `/tmp`:

```bash
cd /tmp
ls
```

**Remember:** Linux paths are case-sensitive. `/Home` and `/home` are different paths.

---

# 11. Understanding and Configuring Nginx

Nginx is a web server that can also act as a reverse proxy, load balancer, and HTTP cache.

It is commonly used to serve static websites and route requests to backend applications.

### 11.1 Install Nginx

Update package information:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable automatic startup:

```bash
sudo systemctl enable nginx
```

### 11.2 Understand Nginx Web Root

Navigate to:

```bash
cd /var/www
ls
```

On a typical Ubuntu/Debian installation, the default website is served from:

```text
/var/www/html
```

Explore it:

```bash
cd /var/www/html
ls
```

The default welcome page is generally:

```text
index.nginx-debian.html
```

You can inspect it using:

```bash
cat index.nginx-debian.html
```

### 11.3 Test Nginx

Check whether the firewall is active:

```bash
sudo ufw status
```

UFW stands for Uncomplicated Firewall. It provides a simpler interface for managing firewall rules.

If UFW is enabled, allow HTTP traffic:

```bash
sudo ufw allow 'Nginx HTTP'
```

Test locally:

```bash
curl http://localhost
```

If accessing the server remotely, allow the required HTTP/HTTPS traffic in the cloud firewall or security group as well.

### 11.4 Create a Custom Website

Create a website directory:

```bash
cd /var/www

sudo mkdir website
```

Create an HTML file:

```bash
sudo vim /var/www/website/index.html
```

Example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Linux Website</title>
</head>
<body>
    <h1>Hello from Nginx!</h1>
    <p>My first website hosted on Linux.</p>
</body>
</html>
```

### 11.5 Understand Nginx Configuration

Navigate to:

```bash
cd /etc/nginx
ls
```

Important directories:

```text
/etc/nginx/
├── nginx.conf
├── sites-available/
├── sites-enabled/
├── conf.d/
└── snippets/
```

- `nginx.conf`: Main Nginx configuration file.
- `sites-available/`: Contains website server-block configurations.
- `sites-enabled/`: Contains enabled site configurations, commonly through symbolic links.
- `conf.d/`: Additional configuration files.

### 11.6 Configure a Website

Create a new configuration file:

```bash
sudo vim /etc/nginx/sites-available/website
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/website;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

For testing without a domain, you can temporarily use:

```nginx
server_name _;
```

Enable the website:

```bash
sudo ln -s /etc/nginx/sites-available/website \
/etc/nginx/sites-enabled/website
```

Optionally disable the default website:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

Test configuration:

```bash
sudo nginx -t
```

If the configuration test succeeds, reload Nginx:

```bash
sudo systemctl reload nginx
```

Test:

```bash
curl http://localhost
```

**Important:** Do not restart Nginx without testing configuration changes first. `nginx -t` helps identify syntax errors before applying them.

---

# 12. File Transfer Using FileZilla

FileZilla is a graphical FTP/SFTP client used to transfer files between a local machine and a remote server.

It is particularly useful when working with Linux servers hosted on AWS EC2 or other cloud providers.

### 12.1 SFTP Connection Details

To connect to a Linux server, use:

| Field | Description |
|---|---|
| Host | Server public IP or hostname |
| Protocol | SFTP - SSH File Transfer Protocol |
| Port | 22 (default SSH port) |
| Logon Type | Key file or supported authentication |
| User | Linux username |
| Key File | Private SSH key (`.pem` or supported format) |

### 12.2 Basic Workflow

1. Open FileZilla.
2. Enter the server's IP address.
3. Select SFTP protocol.
4. Configure username and SSH private key.
5. Connect to the server.
6. Navigate to the required remote directory.
7. Drag and drop files between local and remote systems.

Example remote directory:

```text
/home/aman/
```

For website deployment:

```text
/var/www/website/
```

You may need appropriate file permissions to upload files into protected directories.

**Security note:** Never share your private SSH key or upload it to a public location.

---

# 13. Quick Revision Cheat Sheet

## Navigation

```bash
pwd
ls -la
cd directory
cd ..
cd ~
cd /
```

## File and Directory Management

```bash
mkdir folder
mkdir -p a/b/c
touch file.txt
cp file.txt copy.txt
mv old.txt new.txt
rm file.txt
rm -r folder
```

## Reading Files

```bash
cat file.txt
cat -n file.txt
less file.txt
head file.txt
tail file.txt
tail -f file.log
```

## User and Group Management

```bash
whoami
sudo adduser aman
sudo useradd -m rohan
sudo passwd rohan
sudo groupadd developers
sudo usermod -aG developers rohan
groups rohan
```

## Permissions

```bash
ls -l
sudo chown rohan file
sudo chgrp developers file
chmod u+w file
chmod g+w file
chmod o+x file
chmod 755 file
chmod 644 file
```

## Package Management

```bash
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt remove nginx
sudo apt purge nginx
sudo apt autoremove
apt list --installed
```

## Process Management

```bash
ps
ps aux
ps aux | grep nginx
top
htop
kill PID
kill -9 PID
pkill process_name
python3 main.py &
```

## Service Management

```bash
systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
```

## Environment Variables

```bash
echo $HOME
echo $USER
echo $PATH
printenv
export NAME="AMAN"
which python3
source ~/.bashrc
```

## Archives and Compression

```bash
tar -cvf archive.tar folder/
tar -tvf archive.tar
tar -xvf archive.tar
tar -czvf archive.tar.gz folder/
tar -xzvf archive.tar.gz
zip -r archive.zip folder/
unzip archive.zip
gzip file.tar
gunzip file.tar.gz
```

## Cron Jobs

```bash
crontab -e
crontab -l
sudo systemctl status cron
```

## Nginx

```bash
sudo apt install nginx
sudo systemctl status nginx
sudo nginx -t
sudo systemctl reload nginx
curl http://localhost
```

---

# Learning Resources

- [Linux Command Library](https://linuxcommandlibrary.com/)
- [Linux Journey](https://linuxjourney.com/)
- [Ubuntu Documentation](https://help.ubuntu.com/)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Crontab Guru](https://crontab.guru/)

---

## Final Notes

This README covers the Linux fundamentals practiced through hands-on terminal exercises.

The most important thing is not memorizing every command, but understanding:

1. How Linux manages files and directories.
2. How users, groups, and permissions control access.
3. How processes and services work.
4. How environment variables and PATH help execute applications.
5. How cron automates repetitive tasks.
6. How Nginx serves websites and handles HTTP requests.

**DevOps connection:** These fundamentals are used daily when working with Linux servers, Docker containers, Kubernetes nodes, CI/CD pipelines, cloud infrastructure, and application deployments.

Keep practicing these commands directly on a Linux machine rather than only reading them.
