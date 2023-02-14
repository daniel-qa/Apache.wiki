https://blog.hinablue.me/apache-note-about-some-rewrite-note-2011-05/


這裡有兩個東西，第一個是 RewriteCond，第二個是 RewriteRule（暫且不談 RewriteMap）。這兩個是最常見也最常用的東西，大致上可以這麼說：
```
RewriteCond：定義一條重寫測試規則，且測試。
RewriteRule：取得重寫字串，並套入重寫規則。
RewriteLog：可以紀錄重寫規則（看名字應該就知道了）。
RewriteLogLevel：紀錄重寫規則的複雜程度，最小 0 最大 9，顧名思義，9 就是什麼都有。
RewriteBase：重寫規則以哪一個網址層級為基準。
RewriteOptions：最常用是 MaxRedirects=number，限制重寫次數，避免改到服務器掛掉（笑）。
```

然後呢，就直接拿 TextCube 的 .htaccess 來當個簡單的例子吧！
```
# 打開重寫引擎
RewriteEngine On

# 設定基準目錄，從根目錄開始比對
RewriteBase /

# 比對網址，倘若符合 thumbnail，則轉址到 cache 底下，至此結束。
RewriteRule ^(thumbnail)/([0-9]+/.+)$ cache/$1/$2 [L]

# 重新比對網址，倘若結尾是 mp3, mov, ogg, mp4, avi, wmv，不做任何替代，直接 404，至此結束。
RewriteRule (.[^\.]).(mp3|mov|ogg|mp4|avi|wmv)$ - [NC,F,L]

# 設定比對條件，若請求的網址是檔案。
RewriteCond %{REQUEST_FILENAME} -f

# 重新比對網址，倘若是 cache，但是非 sitemap 底下，結尾是 .cache, .xml, .txt, .log，不做任何替代，直接 404，至此結束。
RewriteRule ^(cache)+/+([^sitemap/])(.+[^/]).(cache|xml|txt|log)$ - [NC,F,L]

# 重新比對網址，倘若請求網址是資料夾。
RewriteCond %{REQUEST_FILENAME} -d

# 在結尾加上 /，至此結束。
RewriteRule ^(.+[^/])$ $1/ [L]

# 重新比對網址，倘若請求網址不是檔案。
RewriteCond %{REQUEST_FILENAME} !-f

# 將請求網址轉給 rewrite.php 這支檔案，至此結束，並連同 Query String 一併傳入。
RewriteRule ^(.*)$ rewrite.php [L,QSA]
```

* [.htaccess文件常见到[QSA][NC][L][R][F]的意思](https://www.cnblogs.com/lovebing/p/11459567.html)
```
NC : no case，不区分大小写，忽略大小写；

L : last，表示已是最后一条规则，.htaccess文件解析将退出；

R : redirect，重定向；

F : forbidden，禁止访问。

N : next(从头再来)

NE : noescape (在输出中不对URI进行转义)

NS : nosubreq (不对内部子请求进行处理)

QSA : qsappend (追加查询字符串)

 

T=MIME-type type (强制MIME类型)

S=num skip (跳过后继规则)
```