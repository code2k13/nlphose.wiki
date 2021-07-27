Creating custom sinks is easy. All you need to do is write a program in your favorite programming language, that reads line delimited JSON from *'stdin'* and saves it to a data store. In the below example we will create a custom sink called 'ElasticSearch Sink'

The ElasticSearch sink is basically a simple technique to ingest the output of a nlphose pipleline to an Elasticsearch instance. You can create a simple shell script say called *'es.sh'* , which reads line by line from stdin and uses *'curl'* to ingest data to Elasticsearch.

Here is what the *'es.sh'* file may look like:

```shell
#!/bin/bash
while IFS='$\n' read -r line; do
        curl -s -o /dev/null  -H "Content-Type: application/json" -X POST -d "$line" "localhost:9200/nlphose/data"
done
```

If you are using Docker, you can create a nlphose pipleline that ingests data to Elasticsearch using a single command:

```shell
docker run code2k13/nlphose:latest  /bin/bash -c "twint -s netflix |\
./twint2json.py |\
./senti.py"  | ./es.sh
```

OR
```shell
docker run code2k13/nlphose:latest  /bin/bash -c "twint -s netflix | ./twint2json.py |./senti.py" | ./es.sh
```
> Note the use of *"* in the above command, the script *es.sh* runs outside of the container, on the host machine !

If you are *NOT* using Docker, you can simply use:

```shell
twint -s netflix |\
./twint2json.py |\
./senti.py  |\
./es.sh
```
