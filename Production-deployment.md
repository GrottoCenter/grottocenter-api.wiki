## Requirements

The following tools need to be installed on the developer's computer to be able to deploy the app:

- gcloud
- docker (optional)

### Install gcloud command

- Follow https://cloud.google.com/sdk/docs/
- `gcloud components update`
- `gcloud components install beta`
- `gcloud init`

## Steps to deploy

### Code Deployment

__Warning :__ The deployment script will deploy the app as it is currently in your local computer! So, if you have local changes not committed yet or if you are in a custom branch, it is this code which will be deployed and not the latest commit from the `master` branch!

:warning: **This part needs to be updated** :warning: 

~- Cleanup your local version of the project~

~- Open a terminal and `cd <projectRoot>`~

~- Make sure that the app is correctly working in production mode on your local computer by doing `node app.js --prod`~

~- Make sure that `config/env/production.js` is in your project. _Otherwise ask an other Wikicaves developer for this file which is not check'in to the project because it contains the database credentials._~

~- Run `./localDeploy.sh` and verify that everything is working correctly on the app deployed in your local docker.~

~- [Optional] Run `./DBDeploy.sh [GC2_SSH_USER] [GC2_SSH_PORT] false` to deploy the Grottocenter 2 database content to your local docker and test the app with real data.~

~- Deploy in production by doing `./appEngineDeploy.sh`~

~- Wait for the complete deployment and then verify online that everything works well on the production application.~

~- [Optional] Run `./DBDeploy.sh [GC2_SSH_USER] [GC2_SSH_PORT] true` to deploy the Grottocenter 2 database content to the cloud SQL production database (the previous GC3 database will be overwritten).~

### Elasticsearch update (using Logstash)

You can update the indexes of Elasticsearch with the latest data from the database using Logstash. To do so, launch the script **Logstash_Script_To_Populate_Elasticsearch.sh**. This script will run properly only if there is a **logstash.conf** file next to it (use the one at the repo's root).