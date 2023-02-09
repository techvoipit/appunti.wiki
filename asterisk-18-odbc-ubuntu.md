apt install unixODBC unixODBC-dev odbc-mariadb 
`
/etc/odbcinst.ini
[MariaDB]
Driver=libmaodbc.so
Description=MariaDB Connector/ODBC(Unicode)
Threading=0
UsageCount=1
`
/etc/odbc.ini
Description           = MariaDB connection to 'asterisk' database
Driver                = MariaDB
Database              = asterisk
Server                = localhost
UserName              = asterisk
Password              = password
Port                  = 3306
Socket                = /run/mysqld/mysqld.sock

test di connessione:
echo "select 1" | isql -v asterisk-connector



/etc/asterisk/res_odbc.conf
[asterisk-connector]
enabled => yes
dsn => asterisk-connector
username => asterisk
password => prova
pooling => no
limit => 1
pre-connect => yes

/etc/asterisk/cdr_adaptive_odbc.conf
[asterisk-connector]
connection=asterisk-connector
table=cdr
alias start => calldate
