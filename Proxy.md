## [Apache 設定 Proxy 功能](https://blog.gtwang.org/web-development/apache-proxy/)

* [sslproxyengine](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html#sslproxyengine)

```
Example
<VirtualHost _default_:443>
    SSLProxyEngine on
    #...
</VirtualHost>
```
> 這樣可以訪問  http://118.31.3.137:9480/ies3  (proxy 指定https port 為 9480)

* **Forward Proxy** 

所謂的 forward 模式其實就是提供一般熟知的 proxy 功能，forward proxy 是一個仲介伺服器，在使用者（client）要與原始伺服器（origin server）互相傳遞資料時，它就夾在使用者端與原始伺服器之間幫忙遞送資料，當使用者要抓取原始伺服器的資料時，就送一個 request 至 forward proxy，並註明要原始伺服器的資料，這樣 forward proxy 就會幫忙抓取原始伺服器上的資料後，再傳回給使用者，而這種情況使用者必須自行設定好要使用的 forward proxy。

forward proxy 通常用在封鎖在區域網路的使用者，透過 forward proxy 統一管制使用者所瀏覽的網站，或藉由 cache 功能，減低網路的流量負載。

在 Apache 中若是要啟動 forward proxy 功能，可使用 ProxyRequests 語法，但由於 forward proxy 功能可以讓使用者自己決定瀏覽的網站，所以在開啓這個功能時，也要同時做好相關的安全性設定，只讓有經過認證的使用者使用。

看個最簡單的 forward proxy 範例：
```
ProxyRequests On
ProxyVia On

<Proxy *>
Order deny,allow
Deny from all
Allow from internal.example.com
</Proxy>
```
其實要開啓 forward proxy 的方式就只是把 ProxyRequests 開起而已，再加上權限設定，這裡是設定只有 internal.example.com 可以使用 proxy 功能。ProxyVia 則是開啓 Via 表頭功能，讓所有的 request 與 reply 都加上 Via 表頭。

* **Reverse Proxy**

reverse proxy 以使用者的角度來看，就跟一般的網頁伺服器沒有兩樣，使用者在使用時不需要任何設定，使用者把 reverse proxy 當作一般的網頁伺服器，依照一般正常的程序向 reverse proxy 送出 request，而 reverse proxy 會自己決定向哪一台原始伺服器抓取資料，最後再將抓取到的資料轉送回給使用者，對於使用者而言，reverse proxy 就好像一台普通的網頁伺服器一樣。

reverse proxy 可以讓使用者使用躲在防火牆背後的伺服器，或是用於好幾台伺服器之間的負載平衡，另外也可以讓好幾台伺服器組合成一個單一的 URL 空間。

若要啓動 Apache 的 reverse proxy 功能，可以使用 ProxyPass 語法，或是使用 RewriteRule 語法的 [p] 旗標。

在使用 reverse proxy 時，不需要開啟 ProxyRequests 功能，這個功能若是不小心開啟，會有安全上的問題！所以要注意。

看個最簡單的 reverse proxy 範例：
```
ProxyPass /foo http://foo.example.com/bar
ProxyPassReverse /foo http://foo.example.com/bar
```
這樣 reverse proxy 收到 /foo 的 request，就會去抓取 http://foo.example.com/bar，再送回給使用者。

***

## Proxy 說明

假設今天某公司提供了三個web服務，分別是服務1、服務2、服務3，這間公司希望把這三個服務架在同一台伺服器上，但網頁的port只有80(或https的443)能對外啊，有沒有辦法先讓請求統一發至port 80或443後再轉發給對應服務的port呢？有的，這就是反向代理(reverse proxy)的概念。

![](https://github.com/daniel-qa/Apache/blob/main/PIC/Reverse_Proxy.jpg?raw=true)

(反向代理示意圖)

我們先在伺服器架一個反向代理的服務在port 80上(本篇以Apache為例)，然後設定轉發規則將往後收到的請求根據這個規則轉發至對應的服務。對應的服務處理完後再丟還給反向代理，反向代理再將結果回傳給使用者，完成一次循環。

## Apache設定說明

概念在上面講完了，現在來講講怎麼設定Apache吧。首先啟用Apache的proxy跟proxy_http模組。

sudo a2enmod proxy

sudo a2enmod proxy_http

改/etc/apache2/sites-enabled/裡面的.conf加入以下幾行：

```
<VirtualHost *:80>

        ProxyPreserveHost On

        <Proxy *>
                Order deny,allow
                Allow from all
        </Proxy>

        <Location />
                ProxyPass http://localhost:3000/
                ProxyPassReverse http://localhost:3000/
        </Location>

</VirtualHost>
```

* **將 ProxyPreserveHost 設定為On** 的用意是在當請求被Apache的反向代理轉發給內部對應的服務時，**不要去更動原本瀏覽器寫在請求表頭的Host欄位，Apache請原封不動的轉發**。

* **ProxyPass 這項後面接要轉發的目的地**。假設我有個Node.js寫的web app掛在同一台機器的port 3000上，那我後面就填http://localhost:3000/。

* 至於 **ProxyPassReverse**又是什麼呢？ 假設今天我的服務產生了一個302 Redirect的回傳：

```
HTTP/1.1 302 Found
Location: http://localhost:3000/new/place/
```

反向代理收到這個回傳後不應該原封不動把這個服務產生的回傳直接送回給使用者嘛，因為主機位址是內部使用的localhost:3000對使用者來說是無意義的。

這時如果有**設定 ProxyPassReverse 的話，反向代理就會幫我們把 localhost:3000 替換成原本使用者發來反向代理時的主機位址。這就是 ProxyPassReverse 的功能。**