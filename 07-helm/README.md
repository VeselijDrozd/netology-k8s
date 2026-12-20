# Домашнее задание: Helm

## Содержание

- [Задание 1. Helm-чарт приложения](#задание-1-helm-чарт-приложения)
- [Задание 2. Две версии в разных namespace](#задание-2-две-версии-в-разных-namespace)

---

## Задание 1. Helm-чарт приложения

### Структура чарта

Чарт [`webapp/`](./webapp/):

| Файл | Назначение |
|------|------------|
| [webapp/Chart.yaml](./webapp/Chart.yaml) | Метаданные чарта |
| [webapp/values.yaml](./webapp/values.yaml) | Значения по умолчанию (версия v1, образ nginx:1.25) |
| [webapp/templates/configmap.yaml](./webapp/templates/configmap.yaml) | Страница frontend из ConfigMap |
| [webapp/templates/deployment-frontend.yaml](./webapp/templates/deployment-frontend.yaml) | Deployment frontend |
| [webapp/templates/deployment-backend.yaml](./webapp/templates/deployment-backend.yaml) | Deployment backend |
| [webapp/templates/service-frontend.yaml](./webapp/templates/service-frontend.yaml) | Service frontend |
| [webapp/templates/service-backend.yaml](./webapp/templates/service-backend.yaml) | Service backend |
| [webapp/templates/ingress.yaml](./webapp/templates/ingress.yaml) | Ingress: `/` → frontend, `/api` → backend |

Чарт собирает приложение из прошлых работ, а не отдельный набор объектов на каждое занятие:

- frontend `nginx` и backend `wbitt/network-multitool` — отдельные Deployment, как в задании по сети;
- страница nginx берётся из ConfigMap, как в задании про настройку приложений;
- Ingress ведёт `/` на frontend и `/api` на backend.

В чарт не вошли PVC и RBAC. Том с `hostPath` на одну ноду нельзя отдать трём копиям, а Role пользователя не является частью приложения.

Версия образа задаётся в values (`frontend.image.tag`, `backend.image.tag`, `appVersionLabel`). Хост Ingress уникален для копии: `<релиз>.<namespace>.example.com`. TLS выключен (`ingress.tls.enabled: false`): самоподписанный секрет из прошлого задания был на одно имя `myapp.example.com`.

### Проверка чарта

```bash
helm lint ./webapp
helm template myrelease ./webapp
helm template myrelease ./webapp --set appVersionLabel=v2 --set frontend.image.tag=1.27
```

### Скриншоты

<!-- Положи скрины в img/ и поправь имена файлов при необходимости -->

**helm lint / helm template**

![helm lint](./img/01-helm-lint.png)

---

## Задание 2. Две версии в разных namespace

По условию:
1. версия в `namespace=app1`;
2. вторая версия **в том же** namespace `app1`;
3. третья версия в `namespace=app2`.

### Установка

```bash
# namespace app1 — релиз v1 (values.yaml по умолчанию)
helm upgrade --install webapp-v1 ./webapp \
  --namespace app1 --create-namespace

# namespace app1 — релиз v2: тот же values.yaml, другой tag образа
helm upgrade --install webapp-v2 ./webapp \
  --namespace app1 \
  --set appVersionLabel=v2 \
  --set frontend.image.tag=1.27

# namespace app2 — ещё одна копия (например v1)
helm upgrade --install webapp-v1 ./webapp \
  --namespace app2 --create-namespace
```

### Проверка

```bash
helm list -A
kubectl get deploy,pods,svc -n app1 -o wide
kubectl get deploy,pods,svc -n app2 -o wide

# образы / версии
kubectl get pods -n app1 -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
kubectl get pods -n app2 -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
```

Страница каждой копии (нужен аддон `minikube addons enable ingress`):

```bash
curl --resolve webapp-v1.app1.example.com:80:$(minikube ip) http://webapp-v1.app1.example.com/
curl --resolve webapp-v2.app1.example.com:80:$(minikube ip) http://webapp-v2.app1.example.com/
curl --resolve webapp-v1.app2.example.com:80:$(minikube ip) http://webapp-v1.app2.example.com/
```

### Скриншоты

**helm list -A**

![helm list](./img/02-helm-list.png)

**Ресурсы в app1 (две версии)**

![app1](./img/02-app1.png)

**Ресурсы в app2**

![app2](./img/02-app2.png)

---

## Как сдавать

Ссылка на этот файл в репозитории:

`https://github.com/<username>/<repo>/blob/main/07-helm/README.md`

Скриншоты положи в [`img/`](./img/).
