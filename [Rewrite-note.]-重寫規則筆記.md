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