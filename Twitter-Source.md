The Twitter source is basically made of two discrete programs which work together. To fetch tweets from twitter [twint](https://github.com/twintproject/twint) is used. The output of *twint* is piped to the *twint2json.py* script, which converts it to a nlphose compliant format, which can piped to downstream scripts.

For example, to create a twitter source that fetches tweets about *'netflix'* and injects them to downstream scripts following syntax is used:

```shell
twint -s netflix |\
./twint2json.py |\
./entity.py |\
```

 