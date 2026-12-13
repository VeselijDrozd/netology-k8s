# Домашнее задание: Настройка приложений и управление доступом в Kubernetes

Задание: [2.3.md](https://github.com/netology-code/kuber-homeworks/blob/shkuber-16/2.3/2.3.md)

## Содержание

- [Задание 1. ConfigMap и веб-страница](#задание-1-configmap-и-веб-страница)
- [Задание 2. HTTPS через Secret и Ingress](#задание-2-https-через-secret-и-ingress)
- [Задание 3. RBAC: пользователь developer](#задание-3-rbac-пользователь-developer)

---

## Задание 1. ConfigMap и веб-страница

### Манифесты

- ConfigMap со страницей: [configmap-web.yaml](./configmap-web.yaml)
- Deployment (nginx + multitool): [deployment.yaml](./deployment.yaml)
- Service: [service.yaml](./service.yaml)

`web-content` монтируется в nginx как каталог `/usr/share/nginx/html`, поэтому контейнер отдаёт `index.html` из ConfigMap. В шаблоне занятия том подключается в `/etc/nginx/conf.d`: туда nginx кладёт конфиги сервера, а не HTML, и с `index.html` в этом каталоге он не стартует.

Service в списке файлов на сдачу нет, но без него нельзя проверить страницу и повесить Ingress из задания 2.

### Применение и проверка

```bash
kubectl apply -f configmap-web.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods,svc -l app=web-app
kubectl port-forward svc/web-app 8080:80
```

В другом терминале:

```bash
curl -s http://127.0.0.1:8080
```

### Скриншоты

**port-forward и страница из ConfigMap**

![curl страницы из ConfigMap](./img/ConfigMap.png)

---

## Задание 2. HTTPS через Secret и Ingress

### Манифесты

- Secret: [secret-tls.yaml](./secret-tls.yaml)
- Ingress: [ingress-tls.yaml](./ingress-tls.yaml)

Сертификат самоподписанный, `CN=myapp.example.com`, срок 365 дней. Он уже записан в `secret-tls.yaml` (`type: kubernetes.io/tls`, ключи `tls.crt` и `tls.key` в base64).

Команда, которой он получен:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=myapp.example.com"

kubectl create secret tls tls-secret \
  --cert=tls.crt --key=tls.key \
  --dry-run=client -o yaml > secret-tls.yaml
```

### Применение и проверка

В задании Ingress включается командой microk8s. На minikube это аддон, он слушает 443 на IP ноды:

```bash
minikube addons enable ingress

kubectl apply -f secret-tls.yaml
kubectl apply -f ingress-tls.yaml
kubectl get ingress web-app-tls
```

Запрос идёт на IP minikube, а имя в TLS и в правиле Ingress — `myapp.example.com`:

```bash
curl -k --resolve myapp.example.com:443:$(minikube ip) https://myapp.example.com/
```

Тот же адрес можно прописать в `/etc/hosts` и вызывать без `--resolve`:

```bash
echo "$(minikube ip) myapp.example.com" | sudo tee -a /etc/hosts
curl -k https://myapp.example.com
```

### Скриншоты

**HTTPS через Ingress**

![curl -k https://myapp.example.com](./img/https.png)

---

## Задание 3. RBAC: пользователь developer

### Манифесты

- Role: [role-pod-reader.yaml](./role-pod-reader.yaml)
- RoleBinding: [rolebinding-developer.yaml](./rolebinding-developer.yaml)

Пользователь `developer` в namespace `default` может только смотреть поды и их логи: `get`, `list`, `watch` на `pods` и `pods/log`.

`kubectl describe pod` отдельного глагола не требует: describe читает объект через `get`. Глагола `describe` в RBAC нет, API его не примет.

В minikube RBAC включён по умолчанию, команда `microk8s enable rbac` из задания здесь не нужна.

Сертификат пользователя подписывается CA кластера minikube (`~/.minikube/ca.crt` и `~/.minikube/ca.key`):

```bash
openssl genrsa -out developer.key 2048
openssl req -new -key developer.key -out developer.csr -subj "/CN=developer"
openssl x509 -req -in developer.csr \
  -CA ~/.minikube/ca.crt -CAkey ~/.minikube/ca.key \
  -CAcreateserial -out developer.crt -days 365
```

Проверка из задания идёт через impersonation (`--as`). Учётная запись minikube — admin, ей это разрешено. Клиентский сертификат для этого скриншота не нужен: `--as` подменяет имя пользователя в запросе. Файлы `developer.key`, `developer.csr` и `developer.crt` в каталоге задания — результат команд выше (`CN=developer`, издатель `minikubeCA`).

### Применение и проверка

```bash
kubectl apply -f role-pod-reader.yaml
kubectl apply -f rolebinding-developer.yaml

kubectl get pods --as=developer
kubectl auth can-i get pods --as=developer
kubectl auth can-i get pods/log --as=developer
kubectl auth can-i delete pods --as=developer
kubectl logs -l app=web-app -c nginx --as=developer --tail=5
```

Ожидание: `get`/`logs` разрешены, `delete` — нет (`no`).

### Скриншоты

**Просмотр подов разрешён, доступ к нодам запрещён**

![kubectl get pods --as=developer](./img/rbac.png)
