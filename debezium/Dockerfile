FROM quay.io/debezium/connect:2.7.3.Final
USER root
ENV ORACLE_JDBC_VERSION=21.15.0.0
ADD --chown=kafka:kafka \
https://repo1.maven.org/maven2/com/oracle/database/jdbc/ojdbc11/${ORACLE_JDBC_VERSION}/ojdbc11-${ORACLE_JDBC_VERSION}.jar \
   /kafka/libs/ojdbc11-${ORACLE_JDBC_VERSION}.jar
USER kafka
