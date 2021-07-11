The *'senti.py'* script performs sentiment analysis using the [AFINN technique](https://github.com/fnielsen/afinn). This technique is simple and fast, an ideal choice for creating high performance pipelines, where accuracy is not important. This script accepts nlphose compliant JSON records (one record per newline) and appends an additional attribute called *'afinn_score'* to the JSON record, which signifies the AFINN score of the *'text'* field of the JSON. Negative *'afinn_score'* indicates negative sentiment, while a positive one indicates positive sentiment.

Example usage:

```shell
./file2json.py -n 3 abc.txt |\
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

### Citation

Finn Årup Nielsen, "A new ANEW: evaluation of a word list for sentiment analysis in microblogs", Proceedings of the ESWC2011 Workshop on 'Making Sense of Microposts': Big things come in small packages. Volume 718 in CEUR Workshop Proceedings: 93-98. 2011 May. Matthew Rowe, Milan Stankovic, Aba-Sah Dadzie, Mariann Hardey (editors)