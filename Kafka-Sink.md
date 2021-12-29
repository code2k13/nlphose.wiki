The 'kafkasink.py' script writes output of a Nlphose pipeline to a Kafka topic.  It takes two arguments, first one is the *'topic'* to which messages are to be written and second is Kafka broker's *IP:port*. Please note the broker must be accessible from the network the Nlphose pipeline is expected to run. Currently connecting to Kafka via SSL/TLS is not supported.

Example usage:
```shell
files2json.py -n 2 data/input |\
./senti.py |\
./kafkasink.py -topic nlpoutput -endpoint localhost:9092
```
The above pipeline reads local files, converts them to JSON, performs sentiment analysis and writes them to a Kafka topic called 'nlpoutout' on localhost:9092

When used with [kafka2json.py](https://github.com/code2k13/nlphose/wiki/Kafka-Source) and scaling tools like Kubernetes or Docker swarm, massive amount of data can be processed parallelly. The *'kafkasink.py'* and *'kafka2json.py'* scripts make nlphose a true big data tool. Recently I have published an article on creating scalable NLP inference pipelines using Kafka, Nlphose and Kubernetes. You can read the article here : https://ashishware.com/2021/12/12/scalablenlp/ 