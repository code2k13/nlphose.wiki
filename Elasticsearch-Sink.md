The Elasticsearch sink is basically a simple technique to ingest the output of a nlphose pipleline to an Elasticsearch instance. You can create a simple shell script say called *'es.sh'* , which reads line by line from stdin and uses *'curl'* to ingest data to Elasticsearch.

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
