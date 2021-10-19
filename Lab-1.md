## Install Elasticsearch
* Add Key
`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -`

* Install apt-transport-https  package and add to repository definition
```
sudo apt-get update
sudo apt-get install apt-transport-https
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
```

* Install and update Elasticsearch
```
echo "deb https://artifacts.elastic.co/packages/oss-7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
sudo apt-get update
sudo apt-get install elasticsearch
```

* Bind Elasticsearch to local host
```
sudo vim /etc/elasticsearch/elasticsearch.yml

# the following should be updated/uncommented/added to the Network section.  For <PrivateIP> use the IP of your VM
network.host: "<PrivateIP>"
http.port:9200
cluster.initial_master_nodes: ["<PrivateIP>"]
```

* Start Elastic Search
* Curl localhost on port 9200 to ensure it is running

## Install Logstash
* Install Java
`sudo apt-get install default-jre`

* Install Logstash
`sudo apt-get install logstash`

## Install Kibana
`sudo apt-get install kibana`

* Open up the Kibana configuration file at: /etc/kibana/kibana.yml, and make sure you have the following configurations defined - replace <YourPrivateIP> with the IP of your Ubuntu system.
```
server.port: 5601
server.host: '<YourPrivateIP>'
elasticsearch.hosts: ["http://<YourPrivateIP>:9200"]
```

* Start Kibana
* Go to http://<YourPrivateIP>:5601 to view Kibana page

## Installing Beats
`sudo apt-get install metricbeat`
* Start metricbeat
* Start Logstash

## 
* In Kibana, go to Stack Management → Kibana -> Index Patterns. Kibana should display the Logstash index and along with the Metricbeat index if you followed the steps for installing and running Metricbeat).
* Define Index pattern as “logstash-*”