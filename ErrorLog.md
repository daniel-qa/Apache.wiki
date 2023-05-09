https://httpd.apache.org/docs/2.4/mod/core.html#errorlog



描述：	服務器將記錄錯誤的位置

句法：	ErrorLog file-path|syslog[:[facility][:tag]]

ex:

```
ErrorLog "/var/log/httpd/error_log"
```

```
ErrorLog  /var/log/httpd/error_log

```

* 自定格式
```
CustomLog "|/usr/sbin/rotatelogs /etc/httpd/logs/site1/access_log.%Y-%m-%d 86400" common
ErrorLog  "|/usr/sbin/rotatelogs /etc/httpd/logs/site1/error_log.%Y-%m-%d 86400"
```

