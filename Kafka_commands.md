
## To list the topics
/opt/kafka/bin/kafka-topics.sh --list --zookeeper localhost:2181

## To run the console consumer
opt/kafka/bin/kafka-console-consumer.sh --zookeeper localhost:2181  --topic <topic name>
/opt/kafka/bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic ntpprod.learning.events.failed --from-beginning

## To get the topics offset
/opt/kafka/bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic <topic name> --time -1

## To describe the topic
/opt/kafka/bin/kafka-topics.sh --describe --zookeeper localhost:2181  --topic <topic name>

## To alter the topic or To increase the partion
/opt/kafka/bin/kafka-topics.sh --zookeeper localhost:2181 --alter --topic <topic name> --partitions 6

## To reassign the partion or increase the replication of topics
/opt/kafka/bin/kafka-reassign-partitions.sh --zookeeper localhost:2181 --reassignment-json-file ~/sample.json --execute
<br/>/opt/kafka/bin/kafka-reassign-partitions.sh --zookeeper localhost:2181 --reassignment-json-file ~/sample.json --verify