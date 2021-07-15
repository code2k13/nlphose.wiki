The *'[jq](https://stedolan.github.io/jq/)'* is an important tool of the nlphose suite. It is often used to filter out JSON records in a pipeline based on scores or results returned by various scripts. It can also be used to transform and selectively retrieve pieces of information from JSON. It is referred to as the *'sed of JSON'* and is a very powerful tool. A detailed description of it's features and functionalities will need a wiki of it's own !

Here is the link to some examples from it's official website : https://stedolan.github.io/jq/tutorial/

Here are some examples on how to use it with nplhose scripts.

📌Only return records with AFINN score grater than 5
```shell
... | jq 'if (.afinn_score) > 5 then .text else empty  end'
```

📌Only return records where language is 'hi' (hindi)
```shell
... | jq ' if .lang == "hi" then .text  else empty  end'
```

📌Only return records where the top label after sentiment analysis using Transformers is 'POSITIVE'
```shell
... | jq 'if (.xfrmr_sentiment_analysis[0].label) == "POSITIVE" then .text else empty  end'
```

📌Return name entities of type 'WORK_OF_ART' where (AFINN) sentiment analysis score is greater than 5'
```shell
... | jq 'if (.afinn_score) > 5 then .entities|.[]| select(.label == "WORK_OF_ART") | .entity else empty end'
```

📌Return the 'text' field along with answer (assuming that Q&A task was performed upstream)
```shell
... | jq '{"text":.text,"answer":.xfrmr_question_answering.answer}
```
