# Домашнее задание: Как работает сеть в K8s

Задание: [3.3.md](https://github.com/netology-code/kuber-homeworks/blob/main/3.3/3.3.md)

Цель — настроить сетевую политику доступа к подам.

Ниже — исходные манифесты, Helm-чарт и команды проверки разрешённого и запрещённого трафика.

## Содержание

- [Стенд](#стенд)
- [Манифесты](#манифесты)
- [Политики](#политики)
- [Применение](#применение)
- [Проверка](#проверка)
- [Скриншоты](#скриншоты)

---

## Стенд

Задание требует кластер с CNI Calico: без него объекты `NetworkPolicy` создаются, но трафик не фильтруется.

Планируемая топология, чтобы закрыть и прошлое ДЗ по установке:

| Роль | Количество |
|------|------------|
| control plane | 3 |
| worker | 4 |
| CNI | Calico |

Namespace в задании назван `App`. В Kubernetes имя namespace должно быть в нижнем регистре, поэтому используется `app`.

---

## Манифесты

Исходные YAML, из которых собран чарт:

| Что | Файл |
|-----|------|
| Namespace | [namespace.yaml](./namespace.yaml) |
| frontend Deployment + Service | [frontend.yaml](./frontend.yaml) |
| backend Deployment + Service | [backend.yaml](./backend.yaml) |
| cache Deployment + Service | [cache.yaml](./cache.yaml) |
| Запрет всего трафика в `app` | [netpol-default-deny.yaml](./netpol-default-deny.yaml) |
| DNS к CoreDNS | [netpol-allow-dns.yaml](./netpol-allow-dns.yaml) |
| frontend → backend | [netpol-frontend.yaml](./netpol-frontend.yaml) |
| backend: вход от frontend, выход к cache | [netpol-backend.yaml](./netpol-backend.yaml) |
| cache: вход только от backend | [netpol-cache.yaml](./netpol-cache.yaml) |

Все три приложения используют образ `wbitt/network-multitool`. Он слушает HTTP `:80` и содержит `curl`, этого достаточно для проверки цепочки.

## Чарт

Чарт [`network-policy/`](./network-policy/):

| Файл | Назначение |
|------|------------|
| [network-policy/Chart.yaml](./network-policy/Chart.yaml) | Метаданные чарта |
| [network-policy/values.yaml](./network-policy/values.yaml) | Образ, реплики, DNS и включение политик |
| [network-policy/templates/namespace.yaml](./network-policy/templates/namespace.yaml) | Namespace релиза |
| [network-policy/templates/deployment.yaml](./network-policy/templates/deployment.yaml) | Deployment frontend, backend и cache |
| [network-policy/templates/service.yaml](./network-policy/templates/service.yaml) | ClusterIP Service с теми же именами |
| [network-policy/templates/networkpolicy.yaml](./network-policy/templates/networkpolicy.yaml) | default-deny, DNS и цепочка доступа |

Имена Service остаются `frontend`, `backend` и `cache`, поэтому проверки `curl` не меняются. Политики можно выключить через `networkPolicy.enabled=false`.

---

## Политики

Разрешён только путь:

```text
frontend → backend → cache
```

Порядок такой:

1. `default-deny` закрывает весь ingress и egress у подов в `app`.
2. `allow-dns` открывает UDP/TCP 53 к CoreDNS. Иначе `curl backend` не резолвит имя, даже если HTTP потом был бы разрешён.
3. `frontend` может ходить только на backend `:80`.
4. `backend` принимает `:80` только от frontend и сам ходит только на cache `:80`.
5. `cache` принимает `:80` только от backend.

Остальные варианты запрещены: frontend → cache, backend → frontend, cache → backend, cache → frontend.

---

## Применение

```bash
helm lint ./network-policy --namespace app
helm template netpol ./network-policy --namespace app

helm upgrade --install netpol ./network-policy \
  --namespace app --create-namespace

kubectl -n app get pods,svc,netpol
```

Те же объекты можно поставить исходными YAML:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f frontend.yaml -f backend.yaml -f cache.yaml
kubectl apply -f netpol-default-deny.yaml -f netpol-allow-dns.yaml
kubectl apply -f netpol-frontend.yaml -f netpol-backend.yaml -f netpol-cache.yaml
```

---

## Проверка

Разрешённый трафик:

```bash
kubectl -n app exec deploy/frontend -- curl -sS -m 3 -o /dev/null -w "%{http_code}\n" http://backend
kubectl -n app exec deploy/backend -- curl -sS -m 3 -o /dev/null -w "%{http_code}\n" http://cache
```

Ожидается HTTP `200`.

Запрещённый трафик:

```bash
kubectl -n app exec deploy/frontend -- curl -sS -m 3 http://cache
kubectl -n app exec deploy/backend -- curl -sS -m 3 http://frontend
kubectl -n app exec deploy/cache -- curl -sS -m 3 http://backend
kubectl -n app exec deploy/cache -- curl -sS -m 3 http://frontend
```

Ожидается ошибка `curl`: timeout или connection timed out.

Дополнительно можно показать, что без Calico те же `NetworkPolicy` трафик не режут. На стенде этого ДЗ CNI будет Calico, поэтому запрещённые проверки должны падать.

---

## Скриншоты

Появятся после развёртывания кластера:

- `kubectl get nodes` — 3 control plane и 4 worker, все `Ready`;
- `kubectl -n kube-system get pods -l k8s-app=calico-node`;
- `kubectl -n app get pods,svc,netpol`;
- успешный `curl` frontend → backend и backend → cache;
- неуспешный `curl` для запрещённых направлений.
