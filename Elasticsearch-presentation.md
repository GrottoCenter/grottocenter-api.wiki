<img src="https://www.elastic.co/fr/assets/blt244a845f141977c3/elastic-logo.svg" width="200" height="100"/>

# Introduction

Grottocenter uses the [Elastic tools suite](https://www.elastic.co/fr/) to perform quick searches over the database. More precisely, we use [Elasticsearch](https://www.elastic.co/products/elasticsearch) and [Logstash](https://www.elastic.co/products/logstash). You need to install both software on your machine to use them. Currently, the installation process is made automatically inside the Docker containers. 

# Elasticsearch
Once launched, Elasticsearch listens to the 9200 port for RESTful requests to create index, populate them, search data etc. For example, if you hit [http://localhost:9200/_all/_search?q=cave](http://localhost:9200/_all/_search?q=cave) with your browser (GET request), Elasticsearch will search the word "cave" through all its indexes and return a JSON result matching this word.

# Logstash
Logstash is used to create and populate the indexes used by Elasticsearch. It takes an **input**, **filters** it and **output** it (to Elasticsearch or somewhere else if needed). 
In Grottocenter, Logstash if executed via the following command using the **logstash.conf** file at the root of the repository to populate the running instance of Elasticsearch:

`sudo /usr/share/logstash/bin/logstash -f logstash.conf`


# Usage
## Indexed data
The data indexed by Elasticsearch through Logstash are the following: 

- ENTRIES (t_entry) with t_description title and body.
- CAVES (t_cave).
- GROTTOS (t_grotto) with t_caver nickname.

The data are totally re-indexed **every monday at 3:00 AM**. Otherwise, Sails updates the indexes using the [npm package elasticsearch](https://www.npmjs.com/package/elasticsearch) via the ControllerService function *treatAndConvert()*.

## Boosted data (= weight)

*In progress...*