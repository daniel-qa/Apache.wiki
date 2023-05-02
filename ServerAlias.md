  * **ServerAlias**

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