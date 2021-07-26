The 'ws.js' is a *experimental* server which can stream output of nlphose pipeline to a web browser using [Socket.IO](https://socket.io/docs/v4) . It runs on port 3000 by default. You can change the default port by setting the *'NLP_WS_PORT'* environment variable or map port 3000 of container (if using docker) to any port from your host machine using below syntax:

```shell
docker run  -p <host_port>:3000 --rm -it code2k13/nlphose:latest
```

> ⚠️ If you plan to use this in a production setup consider using a **reverse proxy with authentication**. For development consider using ngrok or ssh tunneling. Also note that 'CORS' is always enabled on the server, which means you an directly connect to this server from a web browser.

Before piping input to this script ensure that the input follows [line delimited JSON format](https://en.wikipedia.org/wiki/JSON_streaming). If you are piping output of *'jq'*  to this script, use the 'compact format' (-c) :

```shell
twint -s thunderstorm |\
./twint2json.py |\
./entity.py |\
./xformer.py --pipeline question-answering --param 'where did it happen ?' |\
jq  -c 'if (.xfrmr_question_answering.score) > 0.80 then . else empty end' | ./ws.js
```


By default when you use the WebSocket sink  it starts a server on port 3000 and serves a default *'index.html'* page which looks like this:

![](https://raw.githubusercontent.com/code2k13/nlphose/main/docs/images/nlphose_ws.png)


You can create your own page and connecting to the streaming endpoint like this :

```html

<html>
<head>
    <script src="https://cdn.socket.io/3.1.3/socket.io.min.js"
        integrity="sha384-cPwlPLvBTa3sKAgddT6krw0cJat7egBga3DJepJyrLl4Q9/5WLra3rrnMcyTyOnh"
        crossorigin="anonymous"></script>

    <script>
        //Note: You will be using CORS
        var socket = io("http://some_ip:some_port");
        socket.on("connect", () => {
            console.log("Connected ! Waiting for messages ...");
        });
        socket.on('data', function (data) {
            var message = JSON.parse(data.line);
            //do something with message
        });
    </script>
</head>
<body>
</body>
</html>
```

