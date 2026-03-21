#### Terraform
Infrastructure as Code інструмент для декларативного опису та управління інфраструктурою.

## Передумови

Перед початком роботи переконайтесь, що у вас встановлені наступні інструменти:

### Обов'язкові інструменти

| Інструмент | Версія | Призначення | Посилання |
|------------|--------|-------------|-----------|
| **Docker Desktop** | 20.10+ | Контейнеризація та Kubernetes | [Download](https://www.docker.com/products/docker-desktop/) |
| **Minikube** | 1.30+ | Локальний Kubernetes кластер | [Install Guide](https://minikube.sigs.k8s.io/docs/start/) |
| **kubectl** | 1.27+ | CLI для управління Kubernetes | [Install Guide](https://kubernetes.io/docs/tasks/tools/) |
| **Terraform** | 1.0+ | Infrastructure as Code | [Install Guide](https://developer.hashicorp.com/terraform/downloads) |
| **Git** | 2.30+ | Контроль версій | [Download](https://git-scm.com/downloads) |

## Швидкий старт

Цей розділ допоможе вам розгорнути повну інфраструктуру на локальній машині за 10-15 хвилин.

### Крок 1: Клонування репозиторію

```bash
# Клонуємо проєкт
git clone https://github.com/r3v0h4n/goit-ml-ops.git
cd goit-ml-ops

# Переключаємось на гілку lesson-7
git checkout lesson-7
```

### Крок 2: Запуск локального Kubernetes кластера

```bash
# Запускаємо Minikube з необхідними ресурсами
minikube start --cpus=2 --memory=4096 --driver=docker

# Перевіряємо статус кластера
minikube status
```

**Пояснення:**
- `--cpus=2` - виділяємо 2 CPU cores для кластера
- `--memory=4096` - виділяємо 4 GB RAM
- `--driver=docker` - використовуємо Docker як драйвер віртуалізації

**Очікуваний результат:**
```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

### Крок 3: Розгортання ArgoCD

ArgoCD - це GitOps контролер, який буде автоматично розгортати наші додатки.

```bash
cd argocd

# Ініціалізуємо Terraform
terraform init

# Переглядаємо план розгортання
terraform plan

# Застосовуємо конфігурацію
terraform apply
```

**Що відбувається під капотом:**
1. Terraform створює namespace `infra-tools` у Kubernetes
2. Встановлюється ArgoCD через Helm chart
3. Конфігуруються ресурси для оптимальної роботи на локальній машині
4. Налаштовуються RBAC правила та сервіси

**Час розгортання:** ~2-3 хвилини

Terraform запитає підтвердження. Введіть `yes` та натисніть Enter.

**Очікуваний результат:**
```
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:

argocd_access_info = <<EOT

ArgoCD успішно розгорнуто!
...
EOT
```

### Крок 4: Доступ до ArgoCD UI

Після успішного розгортання отримаємо пароль адміністратора:

```bash
# Отримуємо пароль (збережіть його!)
kubectl get secret argocd-initial-admin-secret \
  -n infra-tools \
  -o jsonpath="{.data.password}" | base64 --decode && echo
```

**Важливо:** Збережіть цей пароль у безпечному місці. Він буде потрібен для входу в ArgoCD UI.

Налаштовуємо доступ до веб-інтерфейсу:

```bash
# Запускаємо port forwarding (залиште цей термінал відкритим)
kubectl port-forward svc/argocd-server -n infra-tools 8080:80
```

Відкрийте браузер та перейдіть на: **http://localhost:8080**

**Credentials:**
- **Username:** `admin`
- **Password:** пароль, отриманий на попередньому кроці

### Крок 5: Розгортання MLflow

Повернемось в кореневу директорію проєкту:

```bash
# Повертаємось назад (якщо ви все ще в argocd/)
cd ..
```

Тепер розгорнемо MLflow через GitOps (рекомендовано для production)

```bash
# Розгортаємо ArgoCD Application, яка автоматично створить MLflow
kubectl apply -f application.yaml

# Перевіряємо статус синхронізації в ArgoCD UI
# Або через CLI:
kubectl get applications -n infra-tools

**Очікуваний результат:**
```
namespace/mlflow created
deployment.apps/mlflow-server created
service/mlflow-service created
pod/mlflow-server-xxxxx condition met
```

### Крок 6: Доступ до MLflow UI

MLflow UI дозволяє переглядати експерименти, метрики, параметри та артефакти моделей.

#### Для Minikube (рекомендований спосіб):

```bash
# Minikube автоматично створить тунель та відкриє браузер
minikube service mlflow-service -n mlflow
```

**Що відбувається:** Minikube створює NodePort та відкриває браузер з правильним URL (наприклад, http://127.0.0.1:55432)

#### Альтернативний спосіб (port-forward):

```bash
# Запускаємо port forwarding (в новому терміналі)
kubectl port-forward -n mlflow svc/mlflow-service 5000:5000
```

Відкрийте браузер: **http://localhost:5000**

### Крок 7: Перевірка роботи системи

Переконайтесь, що всі компоненти працюють коректно:

```bash
# Статус усіх pods
kubectl get pods --all-namespaces

# Статус сервісів
kubectl get services --all-namespaces

# Детальна інформація про MLflow
kubectl describe deployment mlflow-server -n mlflow
```

**Всі pods повинні мати статус `Running` або `Completed`.**
