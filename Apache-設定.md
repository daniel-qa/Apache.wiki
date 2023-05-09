### apache 啟動/網頁目錄

* 啟動
```
/etc/init.d/httpd start  	# 啟動
/etc/init.d/httpd stop   	# 停止
/etc/init.d/httpd restart	# 重新啟動
```
* 網頁目錄

 /etc/httpd/conf/httpd.conf

Ubuntu 上根本就不用 httpd.conf 這個檔案名稱
```
Apache2 設定檔會存放在 /etc/apache2，
apache2.conf 是針對整個 Apache2 的設定檔， 一般來不用去改
```
會到 /etc/apache2/sites-available 裡去調

預設網站設定
```
/etc/apache2/sites-available/default 這個檔案, 等同 windows 的 httpd.conf 檔
```

* /etc/apache2/sites-enabled 

在 sites-available 資料夾的設定檔有用 a2ensite 指令啟用過的虛擬主機，就會被在 sites-enabled 資料夾來建立一個連回到 sites-available 資料夾設定檔的連結，來讓 Apache 知道那些設定檔有啟用了哩 ! 

* 網頁位置 
```
DocumentRoot /var/www/html
```

* 設定使用者，使用者群組

```
# These need to be set in /etc/apache2/envvars
User ${APACHE_RUN_USER}
Group ${APACHE_RUN_GROUP}

User apache
Group apache
```