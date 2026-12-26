# Домашнее задание: Как работает сеть в K8s

Задание: [3.3.md](https://github.com/netology-code/kuber-homeworks/blob/main/3.3/3.3.md)

Цель — настроить сетевую политику доступа к подам.

Ниже — Helm-чарт и команды проверки разрешённого и запрещённого трафика.

## Содержание

- [Стенд](#стенд)
- [Чарт](#чарт)
- [Политики](#политики)
- [Применение](#применение)
- [Проверка](#проверка)
- [Скриншоты](#скриншоты)

---

## Стенд

Задание требует кластер с CNI Calico: без него объекты `NetworkPolicy` создаются, но трафик не фильтруется.

Топология стенда:

| Роль | Количество |
|------|------------|
| control plane | 3 |
| worker | 4 |
| CNI | Calico |

Namespace в задании назван `App`. В Kubernetes имя namespace должно быть в нижнем регистре, поэтому используется `app`.

---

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

Все три приложения используют образ `wbitt/network-multitool`. Он слушает HTTP `:80` и содержит `curl`, этого достаточно для проверки цепочки.

Имена Service — `frontend`, `backend` и `cache`. Политики можно выключить через `networkPolicy.enabled=false`.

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

Дополнительно можно показать, что без Calico те же `NetworkPolicy` трафик не режут. На стенде CNI — Calico, поэтому запрещённые проверки должны падать.

---

## Скриншоты

**Ноды кластера**

```bash
kubectl get nodes
```

![kubectl get nodes: 3 control plane и 4 worker](./img/nodes.png)

**Calico**

DaemonSet стоит в `calico-system`, потому что Calico установлен через Tigera Operator.

```bash
kubectl -n calico-system get pods -l k8s-app=calico-node
```

![calico-node в namespace calico-system](./img/calico.png)

**Поды, Service и NetworkPolicy**

```bash
kubectl -n app get pods,svc,netpol
```

![Поды, Service и NetworkPolicy в namespace app](./img/resources.png)

**Разрешённый трафик**

```bash
kubectl -n app exec deploy/frontend -- curl -sS -m 3 -o /dev/null -w "%{http_code}\n" http://backend
kubectl -n app exec deploy/backend -- curl -sS -m 3 -o /dev/null -w "%{http_code}\n" http://cache
```

![frontend → backend и backend → cache отвечают 200](./img/allow.png)

**Запрещённый трафик**

```bash
kubectl -n app exec deploy/frontend -- curl -sS -m 3 http://cache
kubectl -n app exec deploy/backend -- curl -sS -m 3 http://frontend
kubectl -n app exec deploy/cache -- curl -sS -m 3 http://backend
kubectl -n app exec deploy/cache -- curl -sS -m 3 http://frontend
```

![Запрещённые направления обрываются по timeout](./img/deny.png)
