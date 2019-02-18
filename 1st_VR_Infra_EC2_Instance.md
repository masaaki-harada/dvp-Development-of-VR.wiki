# 説明
このページはAWS EC2インスタンス＋NginxでJSモジュールを構成する手順の説明です。

# 選択したインスタンスの説明

## EC2インスタンスの種別

Red Hat Enterprise Linux 7.5 (HVM), SSD Volume Type - ami-6b0d5f0d

## インスタンスタイプ

t2.micro  (可変 ECU, 1 vCPU, 2.5 GHz, Intel Xeon Family, 1 GiB メモリ, EBS のみ)

# インスタンス起動直後のおまじないコマンド

アプデと必要ツールインストールと時間合せ

	# yum update -y
	# yum install unzip -y
	# timedatectl set-timezone Asia/Tokyo
	# timedatectl status

# Nginxインストール

## 事前準備

1.viエディタで作成の場合

コマンド：`# vi /etc/yum.repos.d/nginx.repo` 

catで作っても良いですよ！！

	
	[nginx]
	name=nginx repo
	baseurl=http://nginx.org/packages/centos/7/$basearch/
	gpgcheck=0
	enabled=1
	

2.catコマンドEOFで作る場合

ターミナルで次をコピペ
	
	cat << 'EOF' >/etc/yum.repos.d/nginx.repo
	[nginx]
	name=nginx repo
	baseurl=http://nginx.org/packages/centos/7/$basearch/
	gpgcheck=0
	enabled=1
	EOF

## Nginx インスコ

### NGINX JavaScript Moduleはオープンソースインスコです。

	
	# yum -y --enablerepo=nginx install nginx
	# yum -y install nginx-plus-module-njs nginx-module-njs
	

### バージョン確認

	
	# nginx -v
	nginx version: nginx/1.14.0
	

### Nginx設定

一気にSSLまで設定しちゃいます。

1.`/etc/nginx/nginx.conf`の設定

viで編集

worker_processesの下辺りにLoad Moduleを追記

	
	load_module "modules/ngx_http_js_module.so";
	load_module "modules/ngx_stream_js_module.so";

2.`sample`です

本項目もcatで作成するサンプル。

	cat << 'EOF' >/etc/nginx/nginx.conf
	user  nginx;
	worker_processes  1;
	
	load_module "modules/ngx_http_js_module.so";
	load_module "modules/ngx_stream_js_module.so";
	
	error_log  /var/log/nginx/error.log warn;
	pid        /var/run/nginx.pid;
	
	
	events {
	    worker_connections  1024;
	}
	
	http {
	    include       /etc/nginx/mime.types;
	    default_type  application/octet-stream;
	
	    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
	                      '$status $body_bytes_sent "$http_referer" '
	                      '"$http_user_agent" "$http_x_forwarded_for"';
	
	    access_log  /var/log/nginx/access.log  main;
	
	    sendfile        on;
	    #tcp_nopush     on;
	
	    keepalive_timeout  65;
	
	    #gzip  on;
	
	    include /etc/nginx/conf.d/*.conf;
	}
	EOF

### SSL設定

1.コマンドで ***ECC*** で ***PFS*** な自己証明書の作成

	
	# mkdir /work
	# cd /work/
	# openssl ecparam -out eckey.ecparam -name prime256v1 -genkey
	# openssl req -new -x509 -days 3650 -sha256 -newkey ec:eckey.ecparam -subj "/C=JP/ST=Tokyo/L=Shinjuku-ku/O=PTCS/OU=DVP-Infra/CN=DVP" -keyout tmpeckey.pem -out eccert.pem
	# openssl ec -in tmpeckey.pem -out eckey.pem
	# rm -rf eckey.ecparam tmpeckey.pem
	# chmod 400 eckey.pem eccert.pem
	# mkdir /etc/nginx/key/
	# cp -rfp /work/eccert.pem /etc/nginx/key/
	# cp -rfp /work/eckey.pem /etc/nginx/key/
	

2.`/etc/nginx/conf.d/default.conf`の設定

viで編集

	
	server {
	#    listen       80;　コメントアウト
	listen       443 ssl;　追加
	#    server_name  localhost;　コメントアウト
	    server_name  dvp.persol-tech-s.co.jp;　追加
	
	    ssl on;　追加
	    ssl_certificate      /etc/nginx/key/eccert.pem;　追加
	    ssl_certificate_key  /etc/nginx/key/eckey.pem;　追加
	

### 設定のチェック　と　再起動

	# nginx -t -c /etc/nginx/nginx.conf
	# nginx -s reload

### TOPページを雑に変更

	# echo "Now Downloding...." > /usr/share/nginx/html/index.html

# コンテンツの展開

sftpでGitからExportしたアプリをアップロードしておくこと

ここでは/tmpの下にアップロードしてます。

	# cd /tmp
	# unzip mishmash7-master.zip
	# cd mishmash7-master
	# cp -rfp single /usr/share/nginx/html/
	# chown nginx. /usr/share/nginx/html/single -R

# アクセスしてみましょう！

シングルVRバージョンのサイト：[Single-VR](https://ec2-54-199-149-36.ap-northeast-1.compute.amazonaws.com/single/index.html)

おわり

