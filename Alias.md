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

* 兩個網站，有相同的 alias 的設定方式
```
<Virtualhost *:80>

  ServerName wp.johnsonlu.org
  DocumentRoot /var/www/test
  
  Alias /doc/ /var/www/test/doc/
  <Directory "/usr/share/doc/">
  
      #Options可以透過+號或-號來控制目錄權限，例如關閉Index目錄
      #FollowSymLinks是允許連到DocumentRoot以外的其他目錄、MultiViews是多國語言支援
  
      Options -Indexes FollowSymLinks MultiViews
      AllowOverride None    
      Order Deny,Allow
      Deny from all
      
  </Directory>
  
  #Log
  ErrorLog /var/log/error_log

</Virtualhost>
```

