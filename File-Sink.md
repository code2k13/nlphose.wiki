Creating a file sink is very simple. You just redirect output of the pipeline to a file, say *'myfile.txt'* . You will end up with [Line Delimited JSON file](https://en.wikipedia.org/wiki/JSON_streaming)

If you are using Docker, you can do this:

```shell
docker run code2k13/nlphose:latest  /bin/bash -c "twint -s netflix |\
./twint2json.py |\
./senti.py"  > myfile.txt
```

OR
```shell
docker run code2k13/nlphose:latest  /bin/bash -c "twint -s netflix | ./twint2json.py |./senti.py" > myfile.txt
```
> Note the use of *>* in the above command, the script *es.sh* runs outside of the container, on the host machine ! If you want to do this inside the container, then you should mount a local folder as a volume on the container.

If you are *NOT* using Docker, you can simply use:

```shell
twint -s netflix |\
./twint2json.py |\
./senti.py  > myfile.txt
```
