FROM mysql

ENV MYSQL_ROOT_PASSWORD="devopspassword"
ENV MYSQL_DATABASE="accounts"

ADD Docker-db/db_backup.sql /docker-entrypoint-initdb.d/db_backup.sql
