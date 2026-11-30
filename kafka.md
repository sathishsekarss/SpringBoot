Table of contents

1. [What is kafka ?](#what-is-kafka)
1. [What is a kafka topic](#what-is-a-kafka-topic)

## what-is-kafka
Apache Kafka is an open-source, distributed event streaming platform used to publish, store, and process streams of real-time data at high scale. Originally created at LinkedIn, it decouples data producers from data consumers so systems can exchange events asynchronously and reliably.

![Kafka architecture](./assets/kafkaArchitectureDiagram.jpg)

## what-is-a-kafka-topic
A stream of messages belonging to a particular category is called a topic. Data is stored in topics.

Topics are split into partitions. For each topic, Kafka keeps a mini-mum of one partition. Each such partition contains messages in an immutable ordered sequence. A partition is implemented as a set of segment files of equal sizes.
