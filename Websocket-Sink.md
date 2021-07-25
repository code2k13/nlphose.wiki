The 'ws.js' is a *experimental* websocket server which can stream output of nlphose pipeline to a web browser. It runs on port 3000 by default. You can change the default port by setting the *'NLP_WS_PORT'* environment variable or map port 3000 of container to any port from your machine using below syntax:

```shell
docker run  -p <host_port>:3000 --rm -it code2k13/nlphose:latest
```

Another important thing to remember is that this server runs on '127.0.0.1' so it does not accept remote connections. If you plan to use this in a production setup consider using a reverse proxy with authentication. For development consider using ngrok or ssh tunneling. Also note that 'CORS' is always enabled on the server, which means you an directly connect to this server from a webbrowser.
