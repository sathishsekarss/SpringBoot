Table of contents

1. [What is kafka ?](#what-is-kafka)
1. [What is a kafka topic ?](#what-is-a-kafka-topic)
1. [What is a kafka producer ?](#what-is-a-kafka-producer)
1. [What is a kafka consumer ?](#what-is-a-kafka-consumer)

## what-is-kafka
Apache Kafka is an open-source, distributed event streaming platform used to publish, store, and process streams of real-time data at high scale. Originally created at LinkedIn, it decouples data producers from data consumers so systems can exchange events asynchronously and reliably.

![Kafka architecture](./assets/kafkaArchitectureDiagram.jpg)

## what-is-a-kafka-topic
A stream of messages belonging to a particular category is called a topic. Data is stored in topics.

Topics are split into partitions. For each topic, Kafka keeps a mini-mum of one partition. Each such partition contains messages in an immutable ordered sequence. A partition is implemented as a set of segment files of equal sizes.

## what-is-a-kafka-producer
A Kafka producer is a client application that writes (publishes) events or messages to Apache Kafka topics. It acts as the entry point for data into a Kafka cluster, operating independently of consumers so systems stay decoupled and scalable.

## what-is-a-kafka-consumer
A Kafka consumer is a client application that subscribes to and reads events (messages) from one or more Apache Kafka topics. Unlike traditional message queues that delete messages after they are read, Kafka retains events according to topic retention settings, allowing consumers to read streams independently or replay historical data.

Refer this link for detailed information: [Kafka consumers](https://medium.com/@anil.goyal0057/kafka-consumers-full-deep-dive-basic-advanced-606908f60d2f)
