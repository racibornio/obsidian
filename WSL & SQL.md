T1:

mysql -u root -p <nazwa_bazy> # nie trzeba robić poniższego

T2:
SHOW DATABASES;
USE szkolenia;


W pliku `~/.bashrc` możesz dodać aliasy:
alias mysqlon='sudo service mysql start'
alias mysqlgo='mysql -u root -p'
i potem:
mysqlon
mysqlgo


CREATE DATABASE firma_db;
CREATE USER 'root'@'localhost' IDENTIFIED BY 'pass';
GRANT ALL PRIVILEGES ON firma_db.* TO 'root'@'localhost';
FLUSH PRIVILEGES;