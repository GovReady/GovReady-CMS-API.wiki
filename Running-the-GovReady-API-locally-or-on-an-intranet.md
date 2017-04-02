Depending on your network setup and security requirements, you may prefer to run the GovReady API locally rather than connecting to https://plugin.govready.com.  

## Installation

Commands to run to setup Ubuntu 14.04 / 16.04 server:
```
# Install node via nvm
apt-get update
apt-get install git
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | bash
# Follow terminal instruction to restart terminal to start nvm (e.g., logout and log in)
nvm install 6
node -v
npm install -g forever

# Install python (for Let's Encrypt)
apt-get install python

# Install MongoDB
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
# Ubuntu 16.04 has a different key
# sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
service mongod status

# Create database and user
#  see: https://scalegrid.io/blog/getting-started-with-user-management-in-mongodb/ 
#       https://docs.mongodb.com/manual/tutorial/manage-users-and-roles/)

# Install and run GovReady-CMS-API
cd /var/local
git clone https://github.com/GovReady/GovReady-CMS-API.git
cd GovReady-CMS-API
nano .env
npm install
```

Commands to run to setup RHEL 7.2 server:
```
# Change to root
sudo su -

# Install node via nvm
yum update
yum install -y wget git
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | bash
nvm install 6
node -v
npm install -g forever

# Install python (for Let's Encrypt)
# RHEL ships with python 2.7
# yum install -y python

# Install MongoDB
# Below instructions from https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/
# Create MongoDB yum repo file
echo "[mongodb-org-3.4]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.4/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.4.asc" > /etc/yum.repos.d/mongodb-org-3.4.repo
# Install mongodb community edition
yum install -y mongodb-org

# Configure SELinux for MongoDB (https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/)

# Start MongoDB
sudo service mongod start
sudo service mongod status

# Create database and user
#  see: https://scalegrid.io/blog/getting-started-with-user-management-in-mongodb/ 
#       https://docs.mongodb.com/manual/tutorial/manage-users-and-roles/)

# Install and run GovReady-CMS-API
cd /var/local
git clone https://github.com/GovReady/GovReady-CMS-API.git
cd GovReady-CMS-API
touch .env
npm install
```


## Configuration and running the API

Copy `.env.example` to `.env`, and complete the details. The GovReady API uses [Auth0](https://auth0.com) for
authentication, so you will need to create an account (free accounts are available and fully-functional).

```
# Run in foreground
node ./bin/www

# Run in background
forever start ./bin/www 
```