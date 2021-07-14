The *'xformer.py'* is capable of performing multiple tasks on nlphose compliant JSON record. One of this tasks is 'Zero Shot Classification'. The script uses [Huggingface's *zero-shot-classification*](https://huggingface.co/transformers/main_classes/pipelines.html)  pipeline.  To zero shot classification  task the script has to be invoked with following parameters 

* *'--pipeline pipeline zero-shot-classification'* - Indicates that the script should perform 'zero shot classification'
* *'--param 'sad#happy#angry'* - The value of the *'param'* parameter contains a single string, which is made up of the classification labels joined by \#. In this example the labels are [sad,happy,angry].

Currently only 'English' language is supported. To speed up computation a GPU can be used by supplying *'--device n'* where *'n'* is the deviceId (a number) assigned to the GPU by the python libraries. The script adds a *'xfrmr_zero_shot_classification'* attribute to the JSON record, which contains the following data:

* Labels (in descending order of score)
* Scores for each label

>Note: That using this script for first time will cause around 2GB  data to be downloaded. The models are not  part of the docker image and are always downloaded when using the script for very first time.  

Sample usage:

```shell
./file2json.py -n 1 data/1342-0.txt |\
./xformer.py --pipeline zero-shot-classification --param 'sad#happy#angry'
```
> In the above example we are also using *'jq'* to filter the output JSON records to only include where the score is high.

Sample output for the above command
```json
{
  "file_name": "1342-0.txt",
  "id": "a6b201a6-e2ed-11eb-b024-42b45ace4426",
  "text": " “Do you not want to know who has taken it?” cried his wife impatiently.",
  "xfrmr_zero_shot_classification": {
    "labels": [
      "angry",
      "sad",
      "happy"
    ],
    "scores": [
      0.9688540101051331,
      0.023023288697004318,
      0.00812264159321785
    ]
  }
}
```