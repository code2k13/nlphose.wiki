The *'xformer.py'* is capable of performing multiple tasks on nlphose compliant JSON record. One of this tasks is  'Sentiment Analysis'. The script uses [Huggingface's *sentiment-analysis*](https://huggingface.co/transformers/main_classes/pipelines.html)  pipeline. To perform sentiment analysis the the script has to be invoked with following parameters *'--pipeline sentiment-analysis'*. Currently only 'English' language is supported. To speed up computation a GPU can be used by supplying *'--device n'* where *'n'* is the deviceId (a number) assigned to the GPU by the python libraries. The script adds a *'xfrmr_sentiment_analysis'* attribute to the JSON record, which contains sentiment analysis score.

>Note: That using this script for first time will cause around 300 MB data to be downloaded. The models are not  part of the docker image and are always downloaded when using the script for very first time.  



Sample usage, say we want to get all positive sentences in a text file:

```shell
./file2json.py -n 3 data/1342-0.txt |\
./xformer.py --pipeline sentiment-analysis |\
jq 'if (.xfrmr_sentiment_analysis[0].label) == "POSITIVE" then .text else empty  end'

```

Sample output for the above command
```json
{
  "file_name": "1342-0.txt",
  "id": "28772778-e2eb-11eb-9ef6-42b45ace4426",
  "text": " “Why, my dear, you must know, Mrs. Long says that Netherfield is taken by a young man of large fortune from the north of England; that he came down on Monday in a chaise and four to see the place, and was so much delighted with it, that he agreed with Mr.",
  "xfrmr_sentiment_analysis": [
    {
      "label": "POSITIVE",
      "score": 0.9996026158332825
    }
  ]
}
```