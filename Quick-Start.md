You can easily run graphene locally using docker.   
This makes it easy to see how data is stored in Elasticsearch and Cassandra.  

# Docker

Go to https://github.com/graphene-monitoring/graphene-docker   
and then do it like belows:

```bash
$ docker-compose up -d
$ echo "foo.bar 1 `date +%s`" | nc localhost 2003
$ open localhost
// Login grafana using
// id : admin
// password : admin123
```

