### Create a topic by CLI
* kafka-topics.sh --create --zookeeper 127.0.0.1:2181 --replication-factor 3 --partitions 5 --topic business

### topic list
* kafka-topics.sh --list --zookeeper 127.0.0.1:2181
* kafka-topics.sh --list --zookeeper 127.0.0.1:2182
* kafka-topics.sh --list --zookeeper 127.0.0.1:2183

### show consumer detail message
* ./kafka-consumer-groups.sh --bootstrap-server host:9092 --describe  --group group_id