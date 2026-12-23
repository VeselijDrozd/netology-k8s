# Домашнее задание: Установка Kubernetes

Задание: [3.2.md](https://github.com/netology-code/kuber-homeworks/blob/main/3.2/3.2.md)

Цель — установить полноценный кластер Kubernetes.

В качестве решения показываю домашний кластер на Proxmox: он уже работает, в него задеплоены приложение и мониторинг. Код установки и манифесты лежат в отдельном репозитории: [VeselijDrozd/homelab](https://github.com/VeselijDrozd/homelab).

## Содержание

- [Соответствие заданию](#соответствие-заданию)
- [Как устроен кластер](#как-устроен-кластер)
- [Установка](#установка)
- [Приложения в кластере](#приложения-в-кластере)
- [Скриншоты](#скриншоты)
- [Манифесты](#манифесты)
- [Как сдавать](#как-сдавать)

---

## Соответствие заданию

Задание 1 просит кластер из 5 нод: 1 master и 4 worker, CRI containerd, etcd на мастере. Способ установки можно выбрать самостоятельно.

Домашняя лаборатория закрывает цель задания — установлен рабочий kubeadm-кластер, — но топология другая: ресурсов одного сервера Proxmox не хватает на четвёртый worker рядом с GitLab, runner и остальными ВМ.

| Пункт задания | В лаборатории |
|---------------|---------------|
| 1 master | `k8s-master-vm-01`, роль `control-plane` |
| 4 worker | 3 worker: `k8s-worker-vm-01` … `03` |
| CRI containerd | да, Ansible ставит `containerd` и включает `SystemdCgroup` |
| etcd на мастере | да, обычный `kubeadm init`, stacked etcd |
| Способ установки | kubeadm через Ansible, не kubespray |
| HA (задание 2*) | нет: один master, без keepalived |

Все четыре ноды в статусе `Ready`. На скриншоте `kubectl get nodes` master на `v1.36.5`, worker на `v1.36.1`: кластер живой и его уже обновляли, это не свежий `kubeadm init` под версию из playbook.

---

## Как устроен кластер

Гипервизор — Proxmox VE, нода `pve`. Kubernetes-ВМ:

| VMID | Имя | Роль | CPU | RAM на скриншоте |
|------|-----|------|-----|------------------|
| 4301 | k8s-master-vm-01 | control-plane | 2 | ~82% |
| 4401 | k8s-worker-vm-01 | worker | 2 | ~59% |
| 4402 | k8s-worker-vm-02 | worker | 2 | ~46% |
| 4403 | k8s-worker-vm-03 | worker | 2 | ~58% |

Рядом на том же хосте крутятся GitLab, runner, TeamCity, Nexus — поэтому worker три, а не четыре.

Образ ВМ — Ubuntu 22.04 (Jammy) cloud-init с qemu-guest-agent. Агент нужен, чтобы Proxmox и Terraform видели IP гостя.

Сеть подов: `10.244.0.0/16`, CNI — Flannel.

---

## Установка

Цепочка в homelab:

```text
Terraform (ВМ на Proxmox) → Ansible (kubeadm) → манифесты и Helm в кластер
```

Репозиторий: [https://github.com/VeselijDrozd/homelab](https://github.com/VeselijDrozd/homelab)

1. Terraform создаёт ВМ из cloud-образа и пишет Ansible inventory.
2. Playbook [`ansible/k8s-cluster.yml`](https://github.com/VeselijDrozd/homelab/blob/master/ansible/k8s-cluster.yml):
   - на всех нодах: swap off, модули `overlay`/`br_netfilter`, sysctl, containerd, kubeadm/kubelet/kubectl;
   - на master: `kubeadm init`, kubeconfig, Flannel;
   - на worker: `kubeadm join`.
3. Дальше в кластер ставятся Ingress, приложение и мониторинг.

Подготовка нод совпадает с тем, что требует kubeadm: уникальные hostname у ВМ, swap выключен, CRI — containerd.

---

## Приложения в кластере

На скриншоте `kubectl get pods` видны два рабочих namespace.

**`website`** — учебный стек surfhouse: статика, API и MariaDB.

- несколько реплик `surfhouse`;
- `surfhouse-api`;
- `mariadb`.

**`monitoring`** — kube-prometheus-stack:

- Prometheus, Grafana, Alertmanager;
- Prometheus Operator, kube-state-metrics;
- node-exporter на нодах.

Это не проверка «кластер поднялся», а обычная нагрузка лаборатории: поды в `Running`, часть из них живёт уже десятки и сотни дней.

---

## Скриншоты

**ВМ кластера в Proxmox**

![Панель Proxmox: master и три worker](./img/proxmox_panel.jpg)

**Ноды кластера и поды приложения с мониторингом**

![kubectl get nodes и kubectl get pods](./img/k8s_cluster.jpg)

На втором скриншоте:

```bash
kubectl get nodes
kubectl get pods -A | grep -E "^(NAMESPACE|website|monitoring)\b"
```

Все ноды `Ready`. В `website` и `monitoring` поды `Running`.

---

## Манифесты

Правила приёма просят тексты манифестов или ссылки на них. Они в homelab, не дублирую сюда весь каталог.

| Что | Ссылка |
|-----|--------|
| Установка кластера | [ansible/k8s-cluster.yml](https://github.com/VeselijDrozd/homelab/blob/master/ansible/k8s-cluster.yml) |
| Подготовка нод | [ansible/roles/k8s_node](https://github.com/VeselijDrozd/homelab/tree/master/ansible/roles/k8s_node) |
| Control plane | [ansible/roles/k8s_control_plane](https://github.com/VeselijDrozd/homelab/tree/master/ansible/roles/k8s_control_plane) |
| Join worker | [ansible/roles/k8s_worker_node](https://github.com/VeselijDrozd/homelab/tree/master/ansible/roles/k8s_worker_node) |
| Приложение website | [k8s/01-website](https://github.com/VeselijDrozd/homelab/tree/master/k8s/01-website) |
| Мониторинг | [k8s/02-monitoring](https://github.com/VeselijDrozd/homelab/tree/master/k8s/02-monitoring) |

---
