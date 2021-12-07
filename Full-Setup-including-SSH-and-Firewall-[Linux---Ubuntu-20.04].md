Welcome to the ACE wiki!

## Full Setup including SSH and Firewall [Linux - Ubuntu 20.04]   
   **SSH setup**:
* Generate a key, shove the public key in openssh format in `~/.authorized_keys` looks like `ssh_rsa 'DASFASFASVFHDASVFHDASVFDASFDSAFASDFDASFADFSFVASFVDASFVHASDVFHASDVFHADSVFHDASVFHDASV somecomment` you'll be able to login as the user you shove the key into the folder of.
*  if using WinSCP for sftp management import key using PuTTYgen and save in `.ppk` format in your `.ssh` folder as well 
* Check you can login without a password (using the key)
  * Edit `/etc/ssh/sshd_config`
  * Change port, this isn't a security measure, it is just to avoid getting your logs spammed by bots
  * Optionally set PermitRootLogin to yes, some will argue you should never login as root to a server some will
  * Set PasswordAuthentication to no, make sure the key works before doing this
  * `sudo systemctl restart sshd`
  * `sudo systemctl status sshd` ensure its running

**Firewall setup**:
* `sudo ufw allow [yoursshport]` make sure you rebooted sshd otherwise it won't have your new port and will refuse connections
* `sudo ufw allow 9000 allow game port`
* `sudo ufw allow 9001`
* `sudo ufw enable` this will enable the firewall, possibly dropping your ssh connection

**Github**

* Fork Repository and clone using `git clone 'repository url'`
* Create a `/DAT/` directory in `/ACE/` and place your DAT files there

**MariaDB setup**:
* `sudo apt install mariadb-server`
  * `sudo mysql_secure_installation`, say yes to everything and change the root password
  * `sudo mysql -p` to login
* Create 3 databases, `ace_auth`, `ace_shard` and `ace_world` 
  * `CREATE DATABASE db_name;`
* Create 3 users, `ace_auth`, `ace_shard `and `ace_world `with respective access to their databases (ideally you'd limit the access further) Now the firewall setup will prevent you from connecting to your DB externally but that is fine, many sql clients will have an option to use an ssh tunnel to connect for sql clients, dbeaver or heidisql are options that support ssh tunneling.
  * `USE db_name` Selects the DB
  * `CREATE USER 'username'@localhost IDENTIFIED BY 'password';` Creates the user and password
  * `GRANT ALL PRIVILEGES ON 'db_name'.* TO 'username'@localhost;` To grant privileges only for the DB in use
  * `FLUSH PRIVILEGES;` It’s crucial to refresh the privileges once new ones have been awarded
* Load `AuthenticationBase.sql` `ShardBase.sql` `WorldBase.sql` for their respective databases. These can be found in the `[Database\Base]` path
  * `USE db_name` 
  *  `SOURCE [use the full path to 'AuthenticationBase.sql' 'ShardBase.sql' 'WorldBase.sql']`
* Download the latest release of world data, extract and load into your `ace_world` database https://github.com/ACEmulator/ACE-World-16PY + https://github.com/ACEmulator/ACE-World-16PY-Patches

**Dotnet SDK+Runtime**:

* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-ubuntu#2004, use 5.0 instead of 6.0
* From: `/home/asheron/ACE/Source/ACE.Server` COPY `Config.js.example` and rename to `Config.js` when prompted as a duplicate file, then and modify settings, such as DAT folder, passwords and other server settings per your needs. (WinSCP if headless comes in handy here)
* In `ACE/Source`, `run dotnet build`
* In `ACE/Source/ACE.Server/bin/x64/Debug/net5.0` run `sudo dotnet ACE.Server.dll` ACE Server should now launch

**Leave a Remote Instance Running**:

https://linuxize.com/post/how-to-use-linux-screen/
`ctrl+d` does not work with screens when ACE is running to detach. However, you can close the terminal window then reconnect and resume using `screen -r`