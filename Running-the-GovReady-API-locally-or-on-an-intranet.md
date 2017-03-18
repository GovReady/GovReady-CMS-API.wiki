Depending on your network setup and security requirements, you may prefer to run the GovReady API locally rather than connecting to https://plugin.govready.com.  

## Installation

Commands to run to setup Ubuntu 14.04 server:
```
# Install node via nvm
apt-get update
apt-get install git
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | bash
nvm install 5.0
node -v
npm install -g forever

# Install python (for Let's Encrypt)
apt-get install python

# Install MongoDB
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
service mongod status
# Create database and user (https://docs.mongodb.com/manual/tutorial/manage-users-and-roles/)

# Install and run GovReady-CMS-API
cd /var/local
git clone https://github.com/GovReady/GovReady-CMS-API.git
cd GovReady-CMS-API
nano .env
npm install
```

## Configuration and running the API

Copy `.env.example` to `.env`, and complete the details. The GovReady API uses [Auth0](https://auth0.com) for
authentication, so you will need to create an account (free accounts are available and fully-functional).

```
# Run in background
forever start ./bin/www 
```

## Installation Ubuntu 16.04

Commands to run to setup Ubuntu 16.04 server:
```
# Install node via nvm
apt-get update
apt-get install git
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | bash
nvm install 5.0
node -v
npm install -g forever

# Install python (for Let's Encrypt)
apt-get install python

# Install MongoDB
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
sudo apt-get update
sudo apt-get install mongodb-org
# Note: on plugin.govready.com we are using mLab, so we only need to verify that mongo is installed
mongo --version
# If you want to run the mongodb locally, you will need to create a service file. 
# See https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04 for details
# Create database and user (https://docs.mongodb.com/manual/tutorial/manage-users-and-roles/)

# Install and run GovReady-CMS-API
cd /var/local
git clone https://github.com/GovReady/GovReady-CMS-API.git
cd GovReady-CMS-API
nano .env
npm install
```

## Configuration and running the API

Copy `.env.example` to `.env`, and complete the details. The GovReady API uses [Auth0](https://auth0.com) for
authentication, so you will need to create an account (free accounts are available and fully-functional).

```
# Run in background
forever start ./bin/www 
```