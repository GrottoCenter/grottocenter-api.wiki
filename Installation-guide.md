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
./localDeploy.sh
```

Go to [http://localhost:1337/] : homepage

### Update source code

```bash  
cd <project folder>
git pull
```
# Installation guide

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
./localDeploy.sh
```

Go to [http://localhost:1337/] : homepage

### Update source code

```bash  
cd <project folder>
git pull
```

### Update packages

```bash  
sudo npm update
```

## Mac

Help us to fill this section!

## Windows

Help us to fill this section!
### Update packages

```bash  
sudo npm update
```

## Mac

Help us to fill this section!

## Windows

Help us to fill this section!