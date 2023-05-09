## Alias

https://httpd.apache.org/docs/current/mod/mod_alias.html#alias

```
Syntax:	Alias [URL-path] file-path|directory-path
```

> ex
```
Alias "/image" "/ftp/pub/image"
```

* 如果要在[DocumentRoot](https://httpd.apache.org/docs/current/mod/core.html#documentroot) 之外設定 Alias 別名，則需要明確指定允許訪問的目的目錄。
```
Alias "/image" "/ftp/pub/image"
<Directory "/ftp/pub/image">
    Require all granted
</Directory>
```