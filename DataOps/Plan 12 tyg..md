
## 🔄 **Plan: 12 tygodni, 6 bloków tematycznych**

### 🔹 Blok 1: **Fundamenty Dockera i pracy z kontenerami**

**(Tydzień 1–2)**  
📘 **Teoria:**

- Czym są kontenery vs maszyny wirtualne
    
- Dockerfile, obrazy, kontenery, warstwy
    
- Docker CLI (`run`, `build`, `exec`, `volume`, `network`)
    

🔧 **Praktyka:**

- Zbuduj własny `Dockerfile` z prostym skryptem Pythona lub Airflow
    
- Uruchom `hello-world`, `nginx`, `postgres` jako kontenery
    
- Stwórz `docker-compose.yml` z dwoma usługami (np. app + db)
    

---

### 🔹 Blok 2: **CI/CD i automatyzacja deployu danych**

**(Tydzień 3–4)**  
📘 **Teoria:**

- Czym jest CI/CD, pipeline, runner, artefakty
    
- GitHub Actions / GitLab CI / Jenkins – porównanie
    

🔧 **Praktyka:**

- Stwórz pipeline GitHub Actions, który:
    
    - uruchamia testy,
        
    - buduje obraz Dockera,
        
    - deployuje Airflow DAG na S3 lub w repo
        
- Użyj `Makefile` lub `bash` do automatyzacji zadań lokalnych
    

---

### 🔹 Blok 3: **Apache Airflow jako orkiestrator danych**

**(Tydzień 5–6)**  
📘 **Teoria:**

- DAG, task, operator, scheduler, executor
    
- XCom, dependencies, retries, SLA
    

🔧 **Praktyka:**

- Uruchom `airflow standalone` lub w Dockerze
    
- Zbuduj 2 DAG-i: jeden do pobierania danych z API, drugi do transformacji Pandas
    
- Zaplanuj DAG do codziennego uruchomienia (cron lub `@daily`)
    

---

### 🔹 Blok 4: **Kubernetes – podstawy**

**(Tydzień 7–8)**  
📘 **Teoria:**

- Pod, Deployment, Service, ConfigMap, Namespace
    
- `kubectl` i pliki YAML
    

🔧 **Praktyka:**

- Zainstaluj `minikube` lub `kind`
    
- Uruchom własny kontenerowy serwis w K8s (np. Streamlit)
    
- Wystaw go na zewnątrz (NodePort / Ingress)
    

---

### 🔹 Blok 5: **Monitoring i logowanie danych**

**(Tydzień 9–10)**  
📘 **Teoria:**

- Logging vs monitoring
    
- Prometheus, Grafana, Fluent Bit, ELK stack – wprowadzenie
    

🔧 **Praktyka:**

- Dodaj logger do DAG-a Airflow lub skryptu ETL
    
- Użyj Prometheus + Grafana z `docker-compose`, żeby zbierać i wizualizować metryki z prostego kontenera
    

---

### 🔹 Blok 6: **Cloud – 1 dostawca na start (np. AWS)**

**(Tydzień 11–12)**  
📘 **Teoria:**

- IAM, S3, EC2, CloudWatch, Lambda – przegląd
    
- Zasady „least privilege” i dobre praktyki bezpieczeństwa
    

🔧 **Praktyka:**

- Załóż darmowe konto AWS
    
- Stwórz bucket S3 i wrzuć dane z lokalnego pipeline
    
- Ustaw prosty job Airflow do zapisu danych do S3
    

---

## 🧰 Wymagane narzędzia

- WSL2 + Ubuntu ARM
    
- Docker (bez GUI), `docker-compose`
    
- Git + GitHub
    
- Python + Pandas
    
- IDE: PyCharm / VSCode
    
- (opcjonalnie) konto na AWS
    

---

## 🎯 Efekt po 3 miesiącach:

- Pracujesz z kontenerami,
    
- Umiesz stworzyć i wdrożyć pipeline danych,
    
- Rozumiesz, jak działa orkiestracja i automatyzacja,
    
- Masz pojęcie o Kubernetes i chmurze,
    
- Budujesz infrastrukturę „as code”.