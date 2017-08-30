### Download
click link to download [KAFKA](http://kafka.apache.org/downloads) & [ZK](http://apache.fayea.com/zookeeper/current/)

### Install zookeeper cluster
* extract the file has been download 
  * _tar -xzvf zookeeper-3.4.10.tar.gz_
  * _mv zookeeper-3.4.10 zookeeper_server_1_
  * _tar -xzvf zookeeper-3.4.10.tar.gz_
  * _mv zookeeper-3.4.10 zookeeper_server_2_
  * _tar -xzvf zookeeper-3.4.10.tar.gz_
  * _mv zookeeper-3.4.10 zookeeper_server_3_
* modify conf file
  * _cd zookeeper_server_1\conf_
  * _mv zoo_sample.cfg zoo.cfg_
  * _vi zoo.cfg_
    * dataDir=/opt/zookeeper/data/server1
    * server.1=zoo1:28881:38881
    * server.2=zoo2:28882:38882
    * server.3=zoo3:28883:38883
### Install kafka cluster
* extract the file has been download 
  * _tar -xzvf kafka_2.11-0.11.0.0.tgz_
  * _mv kafka_2.11-0.11.0.0 kafka_server_1_
  * _tar -xzvf kafka_2.11-0.11.0.0.tgz_ 
  * _mv kafka_2.11-0.11.0.0 kafka_server_2_
  * _tar -xzvf kafka_2.11-0.11.0.0.tgz_ 
  * _mv kafka_2.11-0.11.0.0 kafka_server_3_
 


