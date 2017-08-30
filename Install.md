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
  * server_1
    * _cd zookeeper_server_1\conf_
    * _mv zoo_sample.cfg zoo.cfg_
    * _vi zoo.cfg_
      * dataDir=/opt/zookeeper/data/server1
      * clientPort=2181
      * server.1=zoo1:2888:3888
      * server.2=zoo2:2889:3889
      * server.3=zoo3:2890:3890
  * server_2
    * _cd zookeeper_server_2\conf_
    * _mv zoo_sample.cfg zoo.cfg_
    * _vi zoo.cfg_
      * dataDir=/opt/zookeeper/data/server2
      * clientPort=2182
      * server.1=zoo1:2888:3888
      * server.2=zoo2:2889:3889
      * server.3=zoo3:2890:3890
  * server_3
    * _cd zookeeper_server_3\conf_
    * _mv zoo_sample.cfg zoo.cfg_
    * _vi zoo.cfg_
      * dataDir=/opt/zookeeper/data/server3
      * clientPort=2183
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
* modify conf file
  * server_1
    * _vi server.properties_
      * broker.id=1
      * listeners=PLAINTEXT://127.0.0.1:9092
      * log.dirs=/opt/kafka/logs/kafka1
      * zookeeper.connect=127.0.0.1:2181,127.0.0.1:2182,127.0.0.1:2183
  * server_2
    * _vi server.properties_
      * broker.id=2
      * listeners=PLAINTEXT://127.0.0.1:9093
      * log.dirs=/opt/kafka/logs/kafka2
      * zookeeper.connect=127.0.0.1:2181,127.0.0.1:2182,127.0.0.1:2183
  * server_3
    * _vi server.properties_
      * broker.id=3
      * listeners=PLAINTEXT://127.0.0.1:9094
      * log.dirs=/opt/kafka/logs/kafka3
      * zookeeper.connect=127.0.0.1:2181,127.0.0.1:2182,127.0.0.1:2183

    

 


