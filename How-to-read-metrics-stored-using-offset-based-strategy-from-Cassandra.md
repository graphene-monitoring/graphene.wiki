## Read offset based metrics from Cassandra
Graphene has to split request to ones having smaller range when the requested range is larger than bucketSize.
The following image describes an algorithm that is being used in Graphene to fetch offset based stored data from Cassandra. Let's assume that ```bucketSize = 300``` and requested range is ```[120, 780]```
![offset-read-how](https://user-images.githubusercontent.com/20586173/73605219-d2358300-45de-11ea-927b-e9d158803058.png)

