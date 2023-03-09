[Ref](https://blog.xuite.net/tolarku/blog/485166953-Apache+Virtual+Host+%E5%A4%9A%E7%B6%B2%E5%9F%9F%E7%B6%B2%E7%AB%99%E6%94%BE%E7%BD%AE%E5%9C%A8%E5%90%8C%E4%B8%80%E5%8F%B0%E4%B8%BB%E6%A9%9F%E4%B8%8A)


設定 VirtualHost 目的是使用同一個伺服器架設多個網站，當使用者以不同網域名稱連到該主機時， web server 會依據不同的目的網頁需求，回應不同的網頁內容。

![](https://github.com/daniel-qa/Apache/blob/main/PIC/vhost.png?raw=true)


* 底下例子以上面綠底圖範例作說明 www.n.com 為第一個網站，a.n.com 為第二個增加的網站

* **Step 1：修改 /etc/httpd/conf/httpd.conf**
```
NameVirtualHost *:80
<VirtualHost *:80>
    ServerAdmin webmaster@a.n.com
    DocumentRoot /www/docs/n/a
    ServerName a.n.com
    ErrorLog logs/a.n.com-error_log
    CustomLog logs/a.n.com-access_log common
</VirtualHost>

<VirtualHost *:80>
    ServerAdmin webmaster@www.n.com
    DocumentRoot /www/docs/n
    ServerName www.n.com
    ErrorLog logs/www.n.com-error_log
    CustomLog logs/www.n.com-access_log common
</VirtualHost>
```
再加入第三個網站，只需要再增加 xx.n.com 的 virtualhost 片段即可
```
<VirtualHost *:80>
    ServerAdmin webmaster@xx.n.com
    DocumentRoot /www/docs/n/xx
    ServerName xx.n.com
    ErrorLog logs/xx.n.com-error_log
    CustomLog logs/xx.n.com-access_log common
</VirtualHost>
```

* **Step 2：重新啟動 httpd 測試**

> sudo service httpd restart

* **Step 3：更好的作法**

在 /etc/httpd/conf/httpd.conf 裡增加專屬於 virtualhost 的設定檔，並且 include 近來

> sudo vi /etc/httpd/conf/httpd.conf
```
# Virtual hosts
Include conf/extra/httpd-vhosts.conf
```
sudo vi /etc/httpd/conf/extra/httpd-vhosts.conf  預設可能沒有這個檔案，要自行增加

然後把上面字體「藍色字」的設定部分，全部移動到這個檔案中，然後重新啟動就搞定了~~
> sudo service httpd restart