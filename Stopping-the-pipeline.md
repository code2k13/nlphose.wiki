Because the output of programs is piped to each other there is always a 'performance mismatch'. Some scripts run faster than others, so buffering needs to be used. Thankfully, this is automatically handled by the operating system, we need not worry. However, this will lead to increased memory usage over time.
To stop the piped command without loosing any data, you just need to terminate the first command, which in above cases is *twint*.

First we need to find the process id of the process running twint using below command:
```shell
ps -aux |grep twint
```

then kill it using:
```shell
kill - KILL xxxxx
```
Even if the first command is killed, the data is processed by subsequent commands. DO NOT stop the piped command using CTRL+C if you care about data loss. 