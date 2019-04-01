## Vagrant CentOS7.5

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






- sudo yum upgrade

タイムゾーンの変更（cpコマンド）
- date  => UCTになってる
- sudo cp /usr/share/zoneinfo/Japan /etc/localtime
- date  => JSTになる

postgreSQL(psql (PostgreSQL) 11.2)
- sudo yum install https://download.postgresql.org/pub/repos/yum/11/redhat/rhel-7-x86_64/pgdg-centos11-11-2.noarch.rpm
- sudo yum -y install postgresql11-server postgresql11
- sudo /usr/pgsql-11/bin/postgresql-11-setup initdb
- sudo systemctl start postgresql-11
- systemctl status postgresql-11  => 確認用のコマンド

postgreSQLに入る
- 【これなくてもいい】sudo passwd postgres  => dev.$tkcco21
- sudo su - postgres
- exit  => 出る（vagrant sshしてる状態）
- psql --version（postgreSQLのバージョンの確認）

https://xn--o9j8h1c9hb5756dt0ua226amc1a.com/?p=3161