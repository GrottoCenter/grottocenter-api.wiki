## AWS deployment

Grottocenter beta deployment is based on AWS services.
To help the usage of deployed services, we have put in place the following documentation :
- Deployment of the PostGreSQL database on Amazon RDS : https://docs.google.com/document/d/1nmfGdScWYBWa91L0SRd7LrH5XK_DQKbkGMtVdDQlmgg/edit?usp=sharing
- Deployment of the Grottocenter3 application on EC2 : https://docs.google.com/document/d/1h8cdmlkZJG5SANKLfQQpOR1kNjMQiSKqb-N-LhM1Zlk/edit?usp=sharing
- Creation and configuration of the Lightsail server :
https://docs.google.com/document/d/1hRB9sJ6gXm2nrepli0ipBozq4agg36qQaQCSicxkxQk/edit?usp=sharing
- Deployment of ElasticSearch and Logstash on Lightsail : https://docs.google.com/document/d/1ZarlIOUUWfZvo3jOQ28w8NVA9q9GmK9dIUONhkUw7ZA/edit?usp=sharing


### Elasticsearch and Logstash scripts

On LightSail instance, you will find a folder called `docker-elk/gc_scripts`. It contains various scripts to help you monitor and manage ES and LS instances;