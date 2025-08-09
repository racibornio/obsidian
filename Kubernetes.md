Pobranie:
wget https://dl.k8s.io/release/$(wget -qO- https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl

-> jeśli już była jakaś instalacja:
mv kubectl.1 kubectl

Instalacja:
sudo install -m 755 kubectl /usr/local/bin/kubectl

Sprawdzenie wersji:
kubectl version --client

Użytkownicy Google Kubernetes Engine mogą zainstalować kubectl przy użyciu gcloud:
*gcloud components install kubectl*

Pobranie minikube:
wget https://storage.googleapis.com/minikube/releases/latest/minikube-linux-arm64 -O minikube

Instalacja:
sudo install -m 755 minikube /usr/local/bin/minikube

Sprawdzenie wersji:
minikube version

Potrzebny program iptables:
sudo apt install -y iptables

Potrzebny program conntrack:
sudo apt install -y conntrack

Potrzebny program crictl:
VERSION=$(curl -s https://api.github.com/repos/kubernetes-sigs/cri-tools/releases/latest | grep tag_name | cut -d '"' -f 4)
wget https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-arm64.tar.gz

-> wypakuj i zainstaluj:
tar -xvf crictl-$VERSION-linux-arm64.tar.gz
sudo mv crictl /usr/local/bin/

-> sprawdzenie wersji:
crictl --version

Blokada systemu chroniąca pliki z /tmp przed nadpisaniem przez programy z uprawnieniami roota - Kubernetes tego nie lubi. Polecenie trzeba wydać po każdym restarcie:
sudo sysctl fs.protected_regular=0

Potrzebny nowy profil:
sudo minikube delete
minikube config set driver none
sudo minikube start

Uruchom:
sudo minikube start --driver=none --container-runtime=containerd

...lub - po walkach:
CHANGE_MINIKUBE_NONE_USER=true sudo -E minikube start --driver=none --container-runtime=containerd --force

...działa też normalnie:
minikube start

====================================

Gdy wpisujesz `minikube start`, on:

1. Tworzy lokalne środowisko klastra Kubernetes (np. w Dockerze, WSL-u, maszynie wirtualnej itp.).
    
2. Uruchamia komponenty klastra:
    
    - `kubelet`, `apiserver`, `scheduler`, `controller-manager` itd.
        
3. Ustawia konfigurację `kubectl`, aby działał z tym konkretnym klastrem.

### `kubectl` — **narzędzie do komunikacji z klastrem Kubernetes**

- To `kubectl` (nie `minikube`) służy do zarządzania **bytami Kubernetes** jak:
    
    - 🧱 **Pods** (najmniejsze jednostki)
        
    - 🚀 **Deployments**
        
    - 🏗️ **Services**
        
    - 🌐 **Namespaces**
        
    - 🧩 **ConfigMaps**, **Secrets**, itd.
        

Czyli:

- `minikube` to **platforma, która wystawia lokalny klaster**
    
- `kubectl` to **klient, który z tym klastrem rozmawia**

====================================

minikube stop

Sprawdzenie działających węzłów:
kubectl get nodes

Sprawdzenie działających podów:
kubectl get pods --all-namespaces

Pokaż dashboard (na localhoście i wygenerowanym n-rze portu):
minikube dashboard


==========================================
Uruchom 1-wszą aplikację:
kubectl run ghost --image=ghost:5.59.4 --env="NODE_ENV=development"
kubectl expose pod ghost --port=2368 --type=NodePort

Sprawdź jej URL z n-rem portu:
minikube service ghost
np. http://172.27.138.150:31240

Usunięcie poda, w celu zwolnienia zasobów klastra:
kubectl delete pod ghost

Usunięcie usługi ghost utworzonej polecenie expose:
kubectl delete svc ghost

Sprawdzenie statusu poda i serwisu:
kubectl get pods
kubectl get svc

Przegląd logów:
kubectl logs ghost

==========================================
