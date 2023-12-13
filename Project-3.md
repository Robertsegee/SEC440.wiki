# DB server setup
Setting up boxes   
sudo hostnamectl set-hostname "db01-robert"   
sudo adduser robert   
sudo usermod -aG sudo robert   
10.0.5.201   

sudo hostnamectl set-hostname "db02-robert"   
sudo adduser robert   
sudo usermod -aG sudo robert   
10.0.5.202   

sudo hostnamectl set-hostname "db03-robert"   
sudo adduser robert   
sudo usermod -aG sudo robert   
10.0.5.203   

# MariaDB setup + Galera
sudo apt update -y
sudo apt install mariadb-server -y

Modify this file as shown, /etc/mysql/mariadb.conf.d/60-galera.cnf
# Galera Configuration for DB01,DB02,DB03
## DB01

```ini
[galera]
# Mandatory settings
wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_cluster_name = "robbie cluster"
wsrep_cluster_address = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format = row
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2

# Allow server to accept connections on all interfaces.
bind-address = 0.0.0.0

# Node information
wsrep_node_name = "db01"
wsrep_node_address = "10.0.5.201"

# More settings
#wsrep_provider_options="gcache.size=300M;gcache.page_size=300M"
#wsrep_slave_threads = 1
wsrep_sst_method=rsync
#innodb_flush_log_at_trx_commit = 0
```

## DB01

```ini
[galera]
# Mandatory settings
wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_cluster_name = "robbie cluster"
wsrep_cluster_address = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format = row
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2

# Allow server to accept connections on all interfaces.
bind-address = 0.0.0.0

# Node information
wsrep_node_name = "db02"
wsrep_node_address = "10.0.5.202"

# More settings
#wsrep_provider_options="gcache.size=300M;gcache.page_size=300M"
#wsrep_slave_threads = 1
wsrep_sst_method=rsync
#innodb_flush_log_at_trx_commit = 0
```
## DB03

```ini
[galera]
# Mandatory settings
wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_cluster_name = "robbie cluster"
wsrep_cluster_address = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format = row
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2

# Allow server to accept connections on all interfaces.
bind-address = 0.0.0.0

# Node information
wsrep_node_name = "db03"
wsrep_node_address = "10.0.5.203"

# More settings
#wsrep_provider_options="gcache.size=300M;gcache.page_size=300M"
#wsrep_slave_threads = 1
wsrep_sst_method=rsync
#innodb_flush_log_at_trx_commit = 0
```   

***
# Testing and user creation
Start new Cluster and check status
``` 
sudo galera_new_cluster   
sudo systemctl status mariadb.service
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

```
sudo mysql -u root -p
CREATE USER 'robert'@'%' IDENTIFIED BY '<PASSWORD>';
GRANT ALL PRIVILEGES ON *.* TO 'robert'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

***
# HaProxy
Edit the file /etc/haproxy/haproxy.cfg   on both ha01 and ha02
```
frontend db
    bind *:3306
    mode tcp
    default_backend dbpool
backend dbpool
    balance roundrobin
    mode tcp
    server db01 10.0.5.201:3306 check
    server db02 10.0.5.202:3306 check
    server db03 10.0.5.203:3306 check
```
