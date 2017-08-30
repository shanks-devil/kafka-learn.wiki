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
    * server.1=zoo1:2888:3888
    * server.2=zoo2:2889:3889
    * server.3=zoo3:2890:3890
* create myid file
  * _mkdir /opt/zookeeper/data/server1_
  * _cd server1_
  * _echo "1" > myid_
  * _mkdir /opt/zookeeper/data/server2_
  * _cd server2_
  * _echo "2" > myid_
  * _mkdir /opt/zookeeper/data/server3_
  * _cd server3_
  * _echo "3" > myid_
### Install kafka cluster
* extract the file has been download 
  * _tar -xzvf kafka_2.11-0.11.0.0.tgz_
  * _mv kafka_2.11-0.11.0.0 kafka_server_1_
  * _tar -xzvf kafka_2.11-0.11.0.0.tgz_ 
  * _mv kafka_2.11-0.11.0.0 kafka_server_2_
  * _tar -xzvf kafka_2.11-0.11.0.0.tgz_ 
  * _mv kafka_2.11-0.11.0.0 kafka_server_3_
 


