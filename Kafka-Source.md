The '[kafka2json.py](https://github.com/code2k13/nlphose/blob/main/scripts/kafka2json.py)' listens to a Kafka topic and stream text data to the rest of the pipeline. It takes three arguments, first one is the 'topic' to which messages are to be written, second is Kafka broker's '_IP:port_' and third is the '_groupId_'. Please note the broker must be accessible from the network the Nlphose pipeline is expected to run. Currently connecting to Kafka via SSL/TLS is not supported.

Example usage:

```shell
./kafka2json.py -topic nlphose -endpoint localhost:9092 -groupId grp1 |\
./entity.py |\
./lang.py |\
./xformer.py --pipeline question-answering --param 'How many planets are there?' |\
./kafkasink.py -topic nlpoutput -endpoint localhost:9092
```

The pipeline does following things:

* Listen to a topic called ‘nlphose’ on Kafka
* Named Entity Recognition (automatic geo-tagging of locations)
* Language identification
* Searches for answer of the question “How many planets are there?”, using extractive question answering technique.
* Writes output of the pipeline to a Kafka topic ‘nlpoutput’


When used with 'kafkasink.py' and scaling tools like Kubernetes or Docker swarm, massive amount of data can be processed parallelly. The 'kafkasink.py' and 'kafka2json.py' scripts make nlphose a true big data tool. Recently I have published an article on creating scalable NLP inference pipelines using Kafka, Nlphose and Kubernetes. You can read the article here : https://ashishware.com/2021/12/12/scalablenlp/