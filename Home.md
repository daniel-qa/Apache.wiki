### [Apache 設定](https://github.com/daniel-qa/Apache/wiki/Apache-%E8%A8%AD%E5%AE%9A)


* [Rewrite note.] 重寫規則筆記 [#](https://github.com/daniel-qa/Apache/wiki/%5BRewrite-note.%5D-%E9%87%8D%E5%AF%AB%E8%A6%8F%E5%89%87%E7%AD%86%E8%A8%98)

* [.htaccess](https://github.com/daniel-qa/Apache/wiki/.htaccess)



### Virtual Host 設定

  * [Virtual Host 多網域網站放置在同一台主機上](https://github.com/daniel-qa/Apache/wiki/Virtual-Host-%E5%A4%9A%E7%B6%B2%E5%9F%9F%E7%B6%B2%E7%AB%99%E6%94%BE%E7%BD%AE%E5%9C%A8%E5%90%8C%E4%B8%80%E5%8F%B0%E4%B8%BB%E6%A9%9F%E4%B8%8A)

  * **ServerAlias**
```
ApacheServerAlias指令用於為ServerName指令中指定的主機指定替代域名。當您想要從多個域名或子域提供相同的內容時，這很有用。

ServerAlias以下是如何在 Apache 虛擬主機配置中使用的示例：
```
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com blog.example.com
    DocumentRoot /var/www/html

    # Other configuration directives
</VirtualHost>
```

在此示例中，ServerName設置為example.com, 並ServerAlias設置為www.example.com和blog.example.com。

這意味著對這些域名中的任何一個的請求都將由相同的虛擬主機配置提供服務。

請注意，該ServerAlias指令可以包含多個域名，以空格分隔。此外，該ServerAlias指令必須在<VirtualHost>塊內。