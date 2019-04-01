# Vagrant CentOS7.5

## ホストOS（Mac）

### vagrant初期化
```
$ vagrant init bento/centos-7.5

# => Vagrantfileができるので下記を参考にコメントアウトを外す
...
config.vm.network "forwarded_port", guest: 80, host: 8080
...
config.vm.network "private_network", ip: 192.168.33.10 // 任意で変えてください
```

### ローカルのhostファイルに追記
```
$ sudo vi /etc/hosts

# 以下を追記
192.168.33.10 dev.first-vue.com
```

### ゲストOSにログイン

```
$ vagrant up
$ vagrant ssh
```


## ゲストOS

### yumパッケージを更新
```
$ sudo yum update
```

### タイムゾーンの変更
```
$ date # UCTになってる
$ sudo cp /usr/share/zoneinfo/Japan /etc/localtime
$ date # JSTになる
```

### Git

```
$ git --version # コマンドが見つからない or v1.x なら、v2をインストール
$ sudo yum remove git # 上記でv1なら一回削除
$ sudo yum install https://centos7.iuscommunity.org/ius-release.rpm
$ sudo yum install git2u
$ git --version # v2
```

### Nginx

```
$ sudo yum install http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm
$ sudo yum -y install nginx
$ sudo service nginx start
$ systemctl status nginx # ステータスの確認
$ sudo systemctl enable nginx
```

### Firewall

```
$ sudo iptables -I INPUT -p tcp -m tcp --dport 80 -j ACCEPT
$ sudo iptables -I INPUT -p tcp -m tcp --dport 443 -j ACCEPT
```

### SSL

```
$ sudo mkdir /etc/ssl/private
$ sudo chmod 700 /etc/ssl/private

$ sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt
# ここで質問が出る。答えても答えなくても

$ sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048
```

```
$ sudo vi /etc/nginx/conf.d/ssl.conf
```

### PostgreSQL v11.2

```
$ sudo yum install https://download.postgresql.org/pub/repos/yum/11/redhat/rhel-7-x86_64/pgdg-centos11-11-2.noarch.rpm
$ sudo yum -y install postgresql11-server postgresql11
$ sudo /usr/pgsql-11/bin/postgresql-11-setup initdb
$ psql --version # バージョンの確認
$ sudo systemctl start postgresql-11
$ systemctl status postgresql-11 # 確認用のコマンド
$ sudo su - postgres # PostgreSQLに入る
```

### Node.js

```
$ git clone https://github.com/creationix/nvm.git ~/.nvm
$ vi ~/.bash_profile

# 以下を追記
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

$ source ~/.bash_profile

$ nvm install v10.15.0
```