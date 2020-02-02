## Read offset based metrics from Cassandra
Graphene has to split request to ones having smaller range when the requested range is larger than bucketSize.
The following image describes an algorithm that is being used in Graphene to fetch offset based stored data from Cassandra. Let's assume that ```bucketSize = 300``` and requested range is ```[120, 780]```
![how-offset-read](https://user-images.githubusercontent.com/20586173/73605254-5b4cba00-45df-11ea-8511-b1f6a6a33c01.png)


