# Домашнее задание: Хранение в Kubernetes

## Содержание

- [Задание 1. Volume: обмен данными между контейнерами](#задание-1-volume-обмен-данными-между-контейнерами)
- [Задание 2. PV и PVC](#задание-2-pv-и-pvc)
- [Задание 3. StorageClass](#задание-3-storageclass)

---

## Задание 1. Volume: обмен данными между контейнерами

### Манифест

- [containers-data-exchange.yaml](./containers-data-exchange.yaml)

Deployment `data-exchange`: контейнеры `busybox` и `multitool` используют общий том `emptyDir`.  
`busybox` пишет дату в `/shared/date.log` каждые 5 секунд, `multitool` читает файл через `tail -f`.

### Применение и проверка

```bash
kubectl apply -f containers-data-exchange.yaml
kubectl describe pods -l app=data-exchange
kubectl logs -l app=data-exchange -c multitool -f
```

### Скриншоты

**Описание пода**

![describe pod data-exchange](./img/01-describe.png)

**Чтение общего файла (логи multitool)**

![multitool logs](./img/01-log.png)

---

## Задание 2. PV и PVC

### Манифест

- [pv-pvc.yaml](./pv-pvc.yaml)

Содержит:
- `PersistentVolume` (`local-pv`, `hostPath: /mnt/data`, `Retain`);
- `PersistentVolumeClaim` (`local-pvc`);
- Deployment `data-exchange-pvc` (busybox + multitool на PVC).

### Применение и проверка

```bash
kubectl apply -f pv-pvc.yaml
kubectl get pv,pvc
kubectl logs -l app=data-exchange-pvc -c multitool -f
```

Файл на ноде minikube:

```bash
minikube ssh -- 'cat /mnt/data/date.log | tail'
```

Удаление Deployment и PVC, проверка PV:

```bash
kubectl delete deploy data-exchange-pvc
kubectl delete pvc local-pvc
kubectl describe pv local-pv
```

Проверка файла на диске после удаления PVC и после удаления PV:

```bash
minikube ssh -- 'ls -la /mnt/data; cat /mnt/data/date.log | tail'
kubectl delete pv local-pv
minikube ssh -- 'ls -la /mnt/data; cat /mnt/data/date.log | tail'
```

### Скриншоты

**Чтение данных multitool из PVC**

![multitool log PVC](./img/02-multitool-log.png)

**Файл на локальном диске ноды**

![file on node](./img/02-minikube-log.png)

**Файл после удаления Deployment / PVC / PV**

![file after delete](./img/02-minikube-log-after-delete.png)

### Пояснения (шаги 4–5)

1. **После удаления Deployment и PVC**  
   У PV политика `persistentVolumeReclaimPolicy: Retain`, поэтому том не удаляется и не очищается автоматически. Статус PV становится **Released**: claim уже нет, но данные и объект PV сохраняются.

2. **Файл на локальном диске**  
   PV использует `hostPath` (`/mnt/data` внутри ноды minikube). Это обычная директория на файловой системе ноды, поэтому после удаления PVC файл `date.log` остаётся.

3. **После удаления PV**  
   Удаляется только объект PersistentVolume в API Kubernetes. Каталог `hostPath` и файлы на диске **не удаляются** автоматически — Kubernetes не делает `rm` по `hostPath` при delete PV. Поэтому `date.log` продолжает существовать на ноде.

---

## Задание 3. StorageClass

### Манифест

- [sc.yaml](./sc.yaml)

Содержит:
- `StorageClass` `local-storage` (`kubernetes.io/no-provisioner`, `WaitForFirstConsumer`);
- статический `PersistentVolume` с `storageClassName: local-storage` (нужен для no-provisioner);
- `PersistentVolumeClaim` `local-sc-pvc`;
- Deployment `data-exchange-sc` (busybox + multitool).

### Применение и проверка

```bash
kubectl apply -f sc.yaml
kubectl get sc,pv,pvc
kubectl logs -l app=data-exchange-sc -c multitool -f
```

### Скриншоты

**Чтение данных через PVC на основе StorageClass**

![storageclass multitool log](./img/03-storageclass-log.png)

