# Graphene

## What is Graphene?
Graphene is a java version of [Graphite](https://graphiteapp.org). To
store metrics, it uses [Cassandra](https://github.com/apache/cassandra)
and [Elasticsearch](https://github.com/elastic/elasticsearch) instead of
[Whisper](https://github.com/graphite-project/whisper) to handle data in
a scalable way. It is designed to be compatible with Graphite's API and
easily integrates with Grafana's Graphite datasource.   
In a cloud environment, the metric key increases exponentially. To cope
with this, each metric needs to be managed by time and removed or
archived according to the policy. Graphene is a system that supports
these methods later to help you manage your metrics cost-effectively. It
also supports multi-tenancy for metrics later, so that large numbers of
metrics can be maintained and managed in isolated clusters.

# How does Graphene work?

# Concepts

![Concept](https://github.com/graphene-monitoring/graphene/blob/master/docs/wiki/Home/Concepts.png)

## Input
Input refers to the various metric system interface for receiving metric data.  
For example, you may have multiple inputs like Graphite and InfluxDB.  
Each is based on a different data format and converted by MetricConverter from Graphite or InfluxDB to Graphene.

## Processor
The Graphene Processor queues the GrapheneMetrics converted from the various inputs and immediately handles to process keys and data.

## Store Layer
### Key
The Key refers to a value that can identify the metric.  
It can also mean a Key in Graphite (foo.bar) or a tag and measurement like InfluxDB.
[key concepts](https://docs.influxdata.com/influxdb/v1.7/concepts/key_concepts/)

### Data
The numeric value of the actual metric.  
Currently, we only support Handlers stored in Cassandra, and we plan to support Elasticsearch later.