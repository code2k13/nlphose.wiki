The *'senti.py'* script performs sentiment analysis using the [AFINN technique](https://github.com/fnielsen/afinn). This technique is simple and fast, an ideal choice for creating high performance pipelines, where accuracy is not important. This script accepts nlphose compliant JSON records (one record per newline) and appends an additional attribute called *'afinn_score'* to the JSON record, which signifies the AFINN score of the *'text'* field of the JSON. Negative *'afinn_score'* indicates negative sentiment, while a positive one indicates positive sentiment.

Example usage:

```shell
./file2json.py -n 3 data/1342-0.txt |\
./senti.py  
```

It generates output which is similar to :

```json
 {
  "file_name": "1342-0.txt", 
  "id": "3cb6410a-e265-11eb-a791-9ef7b9a53161", 
  "text": " “Nay,” said Elizabeth, “this is not fair. _ You_ wish to think all the world respectable, and are hurt if I speak ill of anybody.", 
  "afinn_score": -1.0
 }
```

It is also possible to filter JSON records based on "afinn_score" using [jq](https://github.com/code2k13/nlphose/wiki/jq-:-The-swiss-knife-of-JSON-manipulation). In the below example we filter for records(sentences) with strong negative sentiment:
```shell
./file2json.py -n 3 data/1342-0.txt |\
./senti.py  |\
jq 'if (.afinn_score) < -5 then . else empty  end'
```
> 💡 We just searched the whole of ['Pride and Prejudice'](https://www.gutenberg.org/files/1342/1342-0.txt) for sentences containing negative sentiment using a single command !

This produces output similar to :
```json
{
  "file_name": "1342-0.txt",
  "id": "bcb7a5be-e266-11eb-b836-9ef7b9a53161",
  "text": " Mrs. Bennet, to whose apartment they all repaired, after a few minutes’ conversation together, received them exactly as might be expected; 
            with tears and lamentations of regret, invectives against the villainous conduct of Wickham, and complaints of her own sufferings and ill- 
            usage;blaming everybody but the person to whose ill-judging indulgence the errors of her daughter must principally be owing.",
  "afinn_score": -14
}
```

> 📝 NOTE: If you are using Docker you will need to mount your *data* folder as a volume on your container so that *file2json.py* can access your files.

### Citation

Finn Årup Nielsen, "A new ANEW: evaluation of a word list for sentiment analysis in microblogs", Proceedings of the ESWC2011 Workshop on 'Making Sense of Microposts': Big things come in small packages. Volume 718 in CEUR Workshop Proceedings: 93-98. 2011 May. Matthew Rowe, Milan Stankovic, Aba-Sah Dadzie, Mariann Hardey (editors)