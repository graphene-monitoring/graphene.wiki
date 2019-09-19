# Docker

```json
version: '3'

services:
  cassandra:
    image: launcher.gcr.io/google/cassandra2
    ports:
      - 7000:7000
      - 7199:7199
      - 9042:9042
      - 9160:9160
    environment:
      CASSANDRA_CLUSTER_NAME: metric
    container_name: cassandra
  elasticsearch:
    image: barnybug/elasticsearch:1.7.2
    volumes:
      - ./infra/elasticsearch/1.7/elasticsearch.yml:/elasticsearch/config/elasticsearch.yml
    ports:
      - 9200:9200
      - 9300:9300
    container_name: elasticsearch
  graphene-reader:
    image: dark0096/graphene-reader
    ports:
      - 8080:8080
    container_name: graphene-reader
  graphene-writer:
    image: dark0096/graphene-writer
    ports:
      - 2003:2003
    container_name: graphene-writer
  cerebro:
    image: lmenezes/cerebro:0.8.3
    ports:
      - 9000:9000
    container_name: cerebro
  grafana:
    image: grafana/grafana:6.3.5
    ports:
      - 80:3000
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin123
    container_name: grafana
```