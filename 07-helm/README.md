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
| [webapp/values-v2.yaml](./webapp/values-v2.yaml) | Оверрайд для версии v2 (nginx:1.27) |
| [webapp/templates/deployment-frontend.yaml](./webapp/templates/deployment-frontend.yaml) | Deployment frontend |
| [webapp/templates/deployment-backend.yaml](./webapp/templates/deployment-backend.yaml) | Deployment backend |
| [webapp/templates/service-frontend.yaml](./webapp/templates/service-frontend.yaml) | Service frontend |
| [webapp/templates/service-backend.yaml](./webapp/templates/service-backend.yaml) | Service backend |

Компоненты деплоятся **отдельными** Deployment’ами:
- **frontend** — `nginx`
- **backend** — `wbitt/network-multitool`

Версия образа задаётся в values (`frontend.image.tag`, `backend.image.tag`, `appVersionLabel`).

### Проверка чарта

```bash
helm lint ./webapp
helm template myrelease ./webapp
helm template myrelease ./webapp -f webapp/values-v2.yaml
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

# namespace app1 — релиз v2 (другой tag образа)
helm upgrade --install webapp-v2 ./webapp \
  --namespace app1 \
  -f webapp/values-v2.yaml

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
