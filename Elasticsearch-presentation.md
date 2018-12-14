<img src="https://www.elastic.co/fr/assets/blt244a845f141977c3/elastic-logo.svg" width="200" height="100"/>

# Introduction

Grottocenter uses the [Elastic tools suite](https://www.elastic.co/fr/) to perform quick searches over the database. More precisely, we use [Elasticsearch](https://www.elastic.co/products/elasticsearch) and [Logstash](https://www.elastic.co/products/logstash). You need to install both software on your machine to use them. Currently, the installation process is made automatically inside the Docker containers. 

# Elasticsearch <img align="left" src="https://www.elastic.co/fr/assets/blt9a26f88bfbd20eb5/icon-elasticsearch-bb.svg" width="50" height="50" />

Once launched, Elasticsearch listens to the 9200 port for RESTful requests to create index, populate them, search data etc. For example, if you hit [http://localhost:9200/_all/_search?q=cave](http://localhost:9200/_all/_search?q=cave) with your browser (GET request), Elasticsearch will search the word "cave" through all its indexes and return a JSON result matching this word.

# Logstash <img align="left" src="https://www.elastic.co/fr/assets/blt946bc636d34a70eb/icon-logstash-bb.svg" width="50" height="50" />
Logstash is used to create and populate the indexes used by Elasticsearch. It takes an **input**, **filters** it and **output** it (to Elasticsearch or somewhere else if needed). 
In Grottocenter, Logstash if executed via the following command using the **logstash.conf** file at the root of the repository to populate the running instance of Elasticsearch:

`sudo /usr/share/logstash/bin/logstash -f logstash.conf`


# Usage
## Indexed data
The data are totally re-indexed **every monday at 3:00 AM**. Otherwise, Sails updates the indexes using the [npm package elasticsearch](https://www.npmjs.com/package/elasticsearch) via the ControllerService function *treatAndConvert()*.

## Boosted data (= weight)

To improve the quality of the search results, we added *boosts* to some properties of the database. Refer to the [boost documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-boost.html) for more information.

The general rules about boosts are: 
- name :arrow_double_up: **3**
- city :arrow_double_up: **12**
- description / body (long texts) :arrow_double_down: **0.5**

## Synthesis
There are the Grottocenter data on which the search is being performed with their respective boost (if none, boost = 1): 
### ENTRIES (t_entry)
- name :arrow_double_up: **3**
- city :arrow_double_up: **2**
- county
- country
- region

*t_description through **j_entry_description** table*
- descriptions.titles
- descriptions.bodies :arrow_double_down: **0.5**

*t_cave through **j_cave_entry** table*
- caves.names

*t_rigging through **j_entry_rigging** table*
- riggings.titles
- riggings.observations
- riggings.obstacles

*t_location through **t_location** table*
- locations.bodies :arrow_double_down: **0.5**

*t_bibliography through **t_bibliography** table*
- bibliographies.bodies :arrow_double_down: **0.5**

### MASSIFS (t_massif)
- name :arrow_double_up: **3**

*t_entry through **j_massif_cave** table*
- entries.names :arrow_double_up: **3**
- entries.cities :arrow_double_up: **2**
- entries.counties
- entries.countries
- entries.regions

### GROTTOS (t_grotto) with t_caver nickname.
- name :arrow_double_up: **3**
- city :arrow_double_up: **2**
- county
- country
- custom_message

*t_cavers through **j_grotto_caver** table*
- members.nicknames