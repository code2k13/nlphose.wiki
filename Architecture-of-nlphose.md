Nlphose is based on the [*' Unix tools philosophy'*](https://tldp.org/LDP/GNU-Linux-Tools-Summary/html/c1089.htm). The idea is to create simple tools which can work together to accomplish multiple tasks. Nlphose scripts rely on standard *['Filestreams'](https://tldp.org/LDP/GNU-Linux-Tools-Summary/html/c2269.htm)* to read and write data and can be piped together to create complex natural language processing pipelines. Every scripts reads JSON from 'Standard Input' and writes to 'Standard Output'.  All the script expect JSON to be encoded in nlphose compliant format and the output also needs to be nlphose compliant.


## Sources, Processors and Sinks 

![https://raw.githubusercontent.com/code2k13/nlphose/main/nlphose.png](https://raw.githubusercontent.com/code2k13/nlphose/main/nlphose.png)

All nlphose scripts can be categorized into one of the following categories:
* Sources
* Processors
* Sinks

### Sources 
These are scripts that read external text data and output nlphose compliant JSON format on *stdout*. Writing a new source is as easy as writing a Python (or any other language program) that reads text from some place and keeps streaming nlphose compliant JSON records on *stdout*. Currently nlphose comes with two sources:
* [File Source](https://github.com/code2k13/nlphose/wiki/File-Source) 
* [Twitter Source](https://github.com/code2k13/nlphose/wiki/Twitter-Source)

### Processors
These are scripts that read output of the 'Sources' and perform specific NLP task on it. Every source script receives different parameters depending upon the task performed by the script. They read nlphose compliant JSON line by line from *stdin*, perform some NLP task, add new fields to the JSON and write this JSON to *stdout*. It is easy to write your own processor, if any one from the below list does not suit your needs:
* [Sentiment Analysis (AFINN)](https://github.com/code2k13/nlphose/wiki/Sentiment-Analysis-(AFINN))
* [NER (Spacy)](https://github.com/code2k13/nlphose/wiki/Name-Entity-Recognition)
* [Language Identification (FastText)](https://github.com/code2k13/nlphose/wiki/Language-Identification)
* [Chunking (NLTK)](https://github.com/code2k13/nlphose/wiki/Chunking)
* [Sentiment Analysis (Transformers)](https://github.com/code2k13/nlphose/wiki/Sentiment-Analysis-(Transformers))
* [Question Answering (Transformers)](https://github.com/code2k13/nlphose/wiki/Question-Answering)
* [Zero shot Classification (Transformers)](https://github.com/code2k13/nlphose/wiki/Zero-Shot-Classification)
* [jq: Query JSON](https://github.com/code2k13/nlphose/wiki/jq-:-The-swiss-knife-of-JSON-manipulation)

> Note: jq is not actually a NLP tool, but it plays a very important role in functioning of a pipeline. It is like *[sed for JSON](https://stedolan.github.io/jq/)*. It can perform complex conditional transformations on JSON. In nlphose it recommended for filter out the JSON at the end of pipelines based on scores or results of various NLP tasks. You can for example, include a *jq* command towards the end of pipeline to only include JSON records which  have "sentiment analysis score > 0.5 and language == 'en'". Check out the [quickstart examples](https://github.com/code2k13/nlphose/wiki/Quickstart) to see how this tool is used in nlphose pipelines.

### Sinks
These are scripts that save output of a nlphose pipeline to persistent location. These scripts should be only at the end of a pipeline. Currently only one script can be used at a time. Following sinks are available as of now:
* [File sink](https://github.com/code2k13/nlphose/wiki/File-Sink)
* [Elasticsearch sink](https://github.com/code2k13/nlphose/wiki/Elasticsearch-Sink)

Writing a custom sinks is also easy. It just needs to be a program that reads JSON record line by line from  *'stdin'* and writes it to a desired destination (Database, Hadoop cluster, ElasticSearch , anything)



### nlphose Compliant JSON format 

There are two basic rules for creating nlphose compliant JSON format:

* At the bare minimum the JSON fed to any script should have an *"id"* and *"text"* attributes
* The JSON should not contain any newlines (one JSON record per line, aka   [Line Delimited JSON](https://en.wikipedia.org/wiki/JSON_streaming) ). All the scripts treat a newline character on stdin as a end of JSON record.

Examples of nlphose Compliant JSON format:

```json
 {"id": "3cb6410a-e265-11eb-a791-9ef7b9a53161","text": " “Nay,” said Elizabeth, “this is not fair. _ You_ wish to think all the world respectable, and are hurt if I speak ill of anybody."}
```


