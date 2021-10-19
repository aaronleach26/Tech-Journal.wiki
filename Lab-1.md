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
* Install Java