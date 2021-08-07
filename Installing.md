The two ways of installing nlphose are described below :
### Installing and running with Docker
Simply run following command
```
docker run --rm -it code2k13/nlphose:latest
```

📝 To process data from your local files, you will have to mount them as a volume on your container, as shown below:

```shell
docker run  -v /home/data:/usr/src/app/nlphose/scripts/data  --rm -it code2k13/nlphose:latest
```

then start [running examples](https://github.com/code2k13/nlphose/wiki/Quickstart)

### Installing and running without Docker

Prerequisites
* Python 3 
* Linux or Windows

Execute the below commands to install everything that is required.
```shell
git clone https://github.com/code2k13/nlphose
cd nlphose
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

If jq is not installed on your system, you will need to install it aswell
```shell
apt-get install jq
```