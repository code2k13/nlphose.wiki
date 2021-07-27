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
> Note: In the first command, if you want to persist the file you should mount a folder as volume  when running the docker command. In the second command *'myfile.txt'* is created outside of the container, on the host machine. You don't need a volume in this case. 

If you are *NOT* using Docker, you can simply use:

```shell
twint -s netflix |\
./twint2json.py |\
./senti.py  > myfile.txt
```
