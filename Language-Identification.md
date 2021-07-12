The *'lang.py'* script performs language identification using [FastText](https://fasttext.cc/blog/2017/10/02/blog-post.html) and [lid.176.ftz](https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.ftz) model on nlphose compliant JSON record. It appends the *'lang'* attribute to the original JSON, whose value is two letter language code which is detect for the *'text'* attribute. This script does not take any input parameters.


Sample usage:
```shell
./file2json.py -n 3 1342-0.txt |\
./lang.py
```

Sample output from the above command:

```json
{
  "file_name": "1342-0.txt",
  "id": "741e179c-e2e9-11eb-985d-42b45ace4426",
  "text": " “Well, mamma,” said she, when they were all returned to the breakfast room, “and what do you think of my husband? Is not he a charming man? I am sure my sisters must all envy me. I only hope they may have half my good luck. They must all go to Brighton.",
  "lang": "en"
}
```