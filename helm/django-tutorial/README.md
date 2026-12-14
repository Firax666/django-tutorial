# Etap 2 – Uruchomienie aplikacji Django na Kubernetes

## Wymagania

- Docker
- Minikube
- kubectl
- Helm

### Instalacja wymagań:

#### Docker Engine

```
sudo apt update
sudo apt install -y ca-certificates curl
```

Utwórz katalog na klucze repozytoriów:

```
sudo install -m 0755 -d /etc/apt/keyrings
```

Pobierz klucz Docker:

```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
```

Nadaj odpowiednie uprawnienia:

```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Dodaj repozytorium:

```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Zaktualizuj listę pakietów:

```
sudo apt update
```

Wykonaj:

```
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

Uruchom usługę Docker i ustaw jej automatyczne uruchamianie:

```
sudo systemctl enable --now docker
```

Sprawdź, czy działa:

```
sudo systemctl status docker
```

Wciśnij `q`, aby wyjść z widoku statusu.

Domyślnie polecenia Docker wymagają uprawnień administratora. Aby nie wpisywać `sudo` przed każdym poleceniem, można dodać użytkownika do grupy `docker`:

```
sudo usermod -aG docker "$USER"
```

Następnie **wyloguj się całkowicie z Ubuntu i zaloguj ponownie**. Możesz również zrestartować maszynę.

Sprawdź:

```
docker run --rm hello-world
```

Powinien pojawić się komunikat potwierdzający poprawne działanie Dockera.

#### kubectl

Dodaj repozytorium Kubernetes:

```
sudo apt-get update

sudo apt-get install -y \
  apt-transport-https \
  ca-certificates \
  curl \
  gnupg
```

Utwórz katalog na klucze:

```
sudo mkdir -p -m 755 /etc/apt/keyrings
```

Pobierz klucz repozytorium:

```
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Nadaj uprawnienia:

```
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Dodaj repozytorium:

```
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Zainstaluj `kubectl`:

```
sudo apt-get update
sudo apt-get install -y kubectl
```

Sprawdź instalację:

```
kubectl version --client
```

#### Minikube

Najpierw sprawdź architekturę:

```
uname -m
```

Dla `x86_64`:

```
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube

rm minikube-linux-amd64
```

Dla architektury ARM64 należy pobrać `minikube-linux-arm64`.

Sprawdź instalację:

```
minikube version
```

Uruchom:

```
minikube start --driver=docker
```

Pierwsze uruchomienie może pobierać obrazy i komponenty klastra. Po zakończeniu sprawdź:

```
minikube status
```

Następnie:

```
kubectl get nodes
```

Powinien pojawić się jeden węzeł klastra, którego stan docelowo będzie `Ready`.

Sprawdź również wszystkie Pody systemowe:

```
kubectl get pods -A
```

Jeżeli niektóre komponenty początkowo mają stan `ContainerCreating`, poczekaj, aż ich uruchamianie się zakończy.


#### Helm

Pobierz oficjalny skrypt instalacyjny:

```
curl -fsSL -o get_helm.sh \
  https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
```

Nadaj uprawnienia i uruchom:

```
chmod 700 get_helm.sh
./get_helm.sh
```

Po zakończeniu możesz usunąć skrypt:

```
rm get_helm.sh
```

Sprawdź instalację:

```
helm version
```

Powinien zostać wyświetlony numer wersji Helm 4.

#### Kontrola gotowości środowiska

```
sudo -v

docker version

minikube version
minikube status

kubectl version

kubectl get nodes
kubectl get pods -A
kubectl get storageclass

helm version
```

## 1. Uruchomienie klastra

Uruchom Minikube:

```
minikube start
```

Sprawdź, czy klaster działa:

```
kubectl get nodes
```

## 2. Przejście do katalogu projektu

```
cd django-tutorial
```

## 3. Utworzenie namespace

```
kubectl create namespace django
```

## 4. Utworzenie sekretu Django

```
kubectl create secret generic django-tutorial-secret \
  --namespace django \
  --from-literal=DJANGO_SECRET_KEY="$(openssl rand -hex 32)"
```

## 5. Instalacja aplikacji za pomocą Helm

```
helm install django-tutorial ./helm/django-tutorial \
  --namespace django
```

Poczekaj na uruchomienie aplikacji:

```
kubectl rollout status deployment/django-tutorial \
  --namespace django \
  --timeout=5m
```

Sprawdź zasoby:

```
kubectl get pods,pvc,services -n django
```

## 6. Utworzenie konta administratora

Ten krok potrzebny jest, żeby móc zalogować się do aplikacji Django i dodawać pytania (w celu testów bazy danych).

Pobierz nazwę Poda:

```
kubectl get pods -n django
```

Uruchom polecenie tworzące administratora:

```
kubectl exec -it deployment/django-tutorial \
  -n django \
  -c django-tutorial -- \
  python manage.py createsuperuser
```

Postępuj zgodnie z instrukcjami wyświetlanymi w terminalu.

## 7. Dostęp do aplikacji

W osobnym terminalu uruchom przekierowanie portu:

```
kubectl port-forward service/django-tutorial 8000:8000 -n django
```

Aplikacja będzie dostępna pod adresem:

[http://127.0.0.1:8000/](http://127.0.0.1:8000/)

Panel administratora:

[http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

## 8. Sprawdzenie działania

```
kubectl get pods -n django
kubectl get pvc -n django
kubectl get deployments -n django
kubectl get services -n django
```

Oczekiwany stan Poda aplikacji: `Running`, gotowość `1/1`.