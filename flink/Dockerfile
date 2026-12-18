FROM flink:1.19.1-scala_2.12-java17
USER root
ENV FLINK_CONNECTOR_KAFKA_VERSION=3.2.0-1.19
ENV KAFKA_CLIENTS_VERSION=3.7.0
ADD --chown=flink:flink \
https://repo1.maven.org/maven2/org/apache/flink/flink-connector-kafka/${FLINK_CONNECTOR_KAFKA_VERSION}/flink-connector-kafka-${FLINK_CONNECTOR_KAFKA_VERSION}.jar \
   /opt/flink/lib/flink-connector-kafka-${FLINK_CONNECTOR_KAFKA_VERSION}.jar
ADD --chown=flink:flink \
https://repo1.maven.org/maven2/org/apache/kafka/kafka-clients/${KAFKA_CLIENTS_VERSION}/kafka-clients-${KAFKA_CLIENTS_VERSION}.jar \
   /opt/flink/lib/kafka-clients-${KAFKA_CLIENTS_VERSION}.jar
USER flink
