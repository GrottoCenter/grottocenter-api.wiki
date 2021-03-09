## AWS deployment

Grottocenter is evolving, its deployment is now based on AWS services.
To help the usage of deployed services, we have put in place the following documentation :
- Deployment of the MySQL database on Amazon RDS : https://docs.google.com/document/d/1nmfGdScWYBWa91L0SRd7LrH5XK_DQKbkGMtVdDQlmgg/edit?usp=sharing
- Deployment of the Grottocenter3 application on EC2 : https://docs.google.com/document/d/1h8cdmlkZJG5SANKLfQQpOR1kNjMQiSKqb-N-LhM1Zlk/edit?usp=sharing
- Creation and configuration of the Lightsail server :
https://docs.google.com/document/d/1hRB9sJ6gXm2nrepli0ipBozq4agg36qQaQCSicxkxQk/edit?usp=sharing
- Deployment of ElasticSearch and Logstash on Lightsail : https://docs.google.com/document/d/1ZarlIOUUWfZvo3jOQ28w8NVA9q9GmK9dIUONhkUw7ZA/edit?usp=sharing


### Elasticsearch update (using Logstash)

You can update the indexes of Elasticsearch with the latest data from the database using Logstash. To do so, launch the script **Logstash_Script_To_Populate_Elasticsearch.sh**. This script will run properly only if there is a **logstash.conf** file next to it (use the one at the repo's root).