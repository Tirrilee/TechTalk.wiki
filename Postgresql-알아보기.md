## Vaccum

Postgresql에서는 Update, Delete시 물리적으로 Update나 Delete를 해주지 않고 새로운 field에 쓰게 되며, 이전의 field는 FSM(Free Space Map)에 mapping되어 이후 Create되는 필드를 그 공간에 사용할 수 있게 한다.

Postgresql 9.0이상의 버전부터는 postgresql.conf의 autovaccum이 # 즉 disabled 되어있더라도 default로 실행할 수 있게 되어있다.

`$ cd /etc/postgresql/{version}/main/posgresql.conf`