node.js의 pm2에서 80이나 443과 같은 root권한이 필요한 프로세스를 올릴 경우 다음으로 처리한다. 


```
$ sudo apt-get install authbind

$ sudo touch /etc/authbind/byport/80

$ sudo chown yourusername /etc/authbind/byport/80

$ sudo chmod 755 /etc/authbind/byport/80

$ authbind --deep pm2 {실행코드}
```