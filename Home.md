https://httpd.apache.org/docs/2.4/zh-cn/

### [Apache 設定](https://github.com/daniel-qa/Apache/wiki/Apache-%E8%A8%AD%E5%AE%9A)
* [if](https://github.com/daniel-qa/Apache/wiki/conf-%E7%9A%84-if-%E5%8A%9F%E8%83%BD)
* [ErrorLog](https://github.com/daniel-qa/Apache/wiki/ErrorLog) 
* [Alias](https://github.com/daniel-qa/Apache/wiki/Alias)

* [Rewrite note.] 重寫規則筆記 [#](https://github.com/daniel-qa/Apache/wiki/%5BRewrite-note.%5D-%E9%87%8D%E5%AF%AB%E8%A6%8F%E5%89%87%E7%AD%86%E8%A8%98)

* [.htaccess](https://github.com/daniel-qa/Apache/wiki/.htaccess)

### Virtual Host 設定

  * [Virtual Host 多網域網站放置在同一台主機上](https://github.com/daniel-qa/Apache/wiki/Virtual-Host-%E5%A4%9A%E7%B6%B2%E5%9F%9F%E7%B6%B2%E7%AB%99%E6%94%BE%E7%BD%AE%E5%9C%A8%E5%90%8C%E4%B8%80%E5%8F%B0%E4%B8%BB%E6%A9%9F%E4%B8%8A)

  * [ServerAlias](https://github.com/daniel-qa/Apache/wiki/ServerAlias)

  * [Proxy](https://github.com/daniel-qa/Apache/wiki/Proxy)

  * [VirtualHost _default](https://github.com/daniel-qa/Apache/wiki/VirtualHost-_default)

### 問題排除

* **[warn] _default_ VirtualHost overlap on port 80, the first has precedence**

```
是因為第一個虛擬主機配置已經佔用了80端口，所以將會沿用第一虛擬主機的配置。所以不管你第二個，或者第n個虛擬主機怎麼配置，都會沿用第一個虛擬主機的配置，即出現的都是第一個站點的內容。
 
解決的辦法就是將#NameVirtualHost *:80前的註釋去掉。
 
這樣子，再重啟apache就能解決問題了。。
```

* [系統災難還原](https://github.com/daniel-qa/Apache/wiki/%E7%B3%BB%E7%B5%B1%E7%81%BD%E9%9B%A3%E9%82%84%E5%8E%9F)