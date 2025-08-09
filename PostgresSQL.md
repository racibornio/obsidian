1 - Aktualizacja systemu:
sudo apt update && sudo apt upgrade -y

2 - Instalacja:
sudo apt install postgresql postgresql-contrib -y

3 - Sprawdzenie:
sudo systemctl status postgresql

4 - Uruchomienie konsoli postrgres:
sudo -u postgres psql
LUB
psql postgres

Utworzenie bazy danych:
CREATE DATABASE etl_pipeline

Połącz się z bazą:
\c etl_pipeline

Utwórz tabelę:
CREATE TABLE movies (
id SERIAL PRIMARY KEY,
name VARCHAR(255),
description VARCHAR(255),
category VARCHAR(255)
);

CREATE TABLE users (
id SERIAL PRIMARY KEY,
movie_id INTEGER,
rating INTEGER,
FOREIGN KEY (movie_id) REFERENCES movies (id) ON DELETE SET NULL
);

Utworzenie użytkownika:
CREATE USER patryk WITH SUPERUSER CREATEDB CREATEROLE LOGIN;

Koniec sesji:
\q

Nowa sesja:
psql -U patryk -d etl_pipeline


Kopiuj dane z pliku .csv do tabeli:
\copy movies FROM '/home/patryk/Exercise Files/movies.csv' DELIMITER ',' CSV HEADER;

\copy users FROM '/home/patryk/Exercise Files/users.csv' DELIMITER ',' CSV HEADER;


Kopiowanie plików w fizycznego do WLS-a:
cp -r "/mnt/c/Users/Patryk/Documents/Data/LN Course - Data Engineering Foundations/Exercise Files" "/home/patryk/Exercise Files"