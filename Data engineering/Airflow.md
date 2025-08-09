Open source orchestration platforms:
- Apache Airflow
- Apache NiFi
- Prefect
- Dagster
- Airbyte

Proprietary:
- AWS Step Functions
- Google Cloud Composer
- Amazon MWAA

DAG - Directed Acylic Graph, a data structure that represents the dependencies between tasks in a data pipeline.

-------------------------------------
T0:
czy jest airflow:
which airflow

znajdź lokalizację:
find ~ -name airflow -type f 2>/dev/null

Aktywuj .venv - bo w nim jest zainstalowany Airflow:
cd ~/Exercise\ Files/
source .venv/bin/activate
airflow api-server --port 8080

AIRFLOW_HOME
Sprawdź gdzie jest ustawiona teraz:
echo $AIRFLOW_HOME
- jeśli puste, zawsze przy uruchomieniu stworzy sobie przestrzeń w katalogu ~/airflow, czyli /home/patryk/airflow
- jeśli ustawiona na jakiś katalog, to pracuje w nim:
	- export AIRFLOW_HOME=/home/patryk/Exercise Files
- ustawienie na bieżącą ścieżkę:
	- export AIRFLOW_HOME=$PWD
-  ustawienie na stałe - dodaj do pliku ~/.bashrc, ~/.zshrc albo nawet do .venv/bin/activate:
	- export AIRFLOW_HOME="$HOME/Exercise Files/airflow_project"



T1:
airflow api-server --port 8080
http://localhost:8080

T2:
source ~/airflow_env/bin/activate
airflow scheduler

T3 (if needed):
source ~/airflow_env/bin/activate
airflow api-server

1. Create a directory - if not exists:
mkdir -p ~/airflow/dags
2. Create a file:
nano ~/airflow/dags/hello_dag.py

from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def say_hello():
    print("Hello from Airflow!")

with DAG(
    dag_id="hello_dag",
    start_date=datetime(2023, 1, 1),
    schedule_interval="@daily",
    catchup=False
) as dag:
    task = PythonOperator(
        task_id="say_hello",
        python_callable=say_hello
    )


Save the file

3. Wait 15–30 seconds and refresh the UI
UI will show DAG named hello_dag.
Mark its checkbox and press „▶️ Trigger DAG”.