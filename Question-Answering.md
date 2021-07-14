The *'xformer.py'* is capable of performing multiple tasks on nlphose compliant JSON record. One of this tasks is 'Extractive Question Answering'. The script uses [Huggingface's *question-answering*](https://huggingface.co/transformers/main_classes/pipelines.html)  pipeline. To perform question answering task analysis the the script has to be invoked with following parameters 

* *'--pipeline question-answering'* - Indicates that the script should perform 'question answering'
* *'--param 'question_goes_here?'* - The value of the *'param'* parameter is a question for which answer is to be found.

Currently only 'English' language is supported. To speed up computation a GPU can be used by supplying *'--device n'* where *'n'* is the deviceId (a number) assigned to the GPU by the python libraries. The script adds a *'xfrmr_question_answering'* attribute to the JSON record, which contains the following data:

* The score indicating how confident the model is about the answer.
* The start index of answer.
* The end index of answer.
* The answer.

>Note: That using this script for first time will cause around 300 MB data to be downloaded. The models are not  part of the docker image and are always downloaded when using the script for very first time.  



Sample usage:

```shell
./file2json.py -n 1 data/1342-0.txt |\
./xformer.py --pipeline question-answering --param 'what did he eat ?' |\
jq 'if (.xfrmr_question_answering.score) > 0.80 then . else empty end'
```
> In the above example we are also using *'jq'* to filter the output, so as to only include high scoring records in the final output.

Sample output for the above command
```json
{
  "file_name": "1342-0.txt",
  "id": "6cd2a8f6-e2ec-11eb-b157-42b45ace4426",
  "text": "Bingley by a housemaid, and some time afterwards from the two elegant ladies who waited on his sisters. In spite of this amendment, however, she requested to have a note sent to Longbourn, desiring her mother to visit Jane, and form her own judgement of her situation. The note was immediately dispatched, and its contents as quickly complied with. Mrs. Bennet, accompanied by her two youngest girls, reached Netherfield soon after the family breakfast.",
  "xfrmr_question_answering": {
    "score": 0.8115317821502686,
    "start": 443,
    "end": 452,
    "answer": "breakfast"
  }
}
```