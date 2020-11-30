## Linux

### Install NodeJS and NPM (package manager)

- NodeJS (min v8)
- NPM (min 4.1.2)

**Ubuntu**
```bash
sudo apt-get update
sudo apt-get install nodejs npm
sudo apt install nodejs-legacy
```

**Debian**
```bash
sudo mkdir /usr/local/lib/nodejs
sudo tar -xJvf Téléchargements/node-v8.11.3-linux-x64.tar.xz -C /usr/local/lib/nodejs
```

Test your installation:
```bash
node -v
npm -v
```

### Install Docker

See official [Docker documentation](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1)

**Ubuntu**
```bash
sudo apt://docker.io
```

**Debian**
```bash
apt-get install apt-transport-https \\
    bca-certificates \\
    curl \\
    gnupg2 \\
    software-properties-common
curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
apt-key fingerprint 0EBFCD88
add-apt-repository \\
    "deb [arch=amd64] https://download.docker.com/linux/debian \\
    $(lsb_release -cs) \\
    stable"
apt-get update
apt-get install docker-ce
```

Test your installation:
```bash  
docker run hello-world
```

### Install Git client

```bash  
sudo apt-get install git
```

Test your installation:
```bash  
git --version
```

### Install SailsJS

```bash  
sudo npm install -g sails@0.12.0
```

### Get source code

```bash  
cd <project folder>
git clone https://github.com/GrottoCenter/Grottocenter3.git
```

### Install packages

```bash  
sudo npm install
```

### Run the app locally

```bash  
./deployDev.sh
```
Go to [http://localhost:1337/](http://localhost:1337/), you should see the Grottocenter's homepage.

~By using deployDev.sh, you will obtain a database filled with few information. If you want to insert a full Grottocenter SQL dump (provided by Wikicaves for example), move your .sql file in the /sql folder, with the appropriate date (example: a SQL dump from the 14/10/2018 should be renamed *20181014_whatever_name_you_want.sql*).~

:warning: Currently, running `deployDev.sh` with the current project /sql folder will create an empty database. Ask us the dump currently used in development and production!

### Update source code

```bash  
cd <project folder>
git pull
```

### Update packages

```bash  
npm update
```

## Mac

Help us to fill this section!

## Windows

Help us to fill this section!