# Инструкция. Задание 6 — StorageClass: динамическое провижинирование

**Цель:** PVC без ручного PV — диск создаётся сам.

---

## Ход работы

### Шаг 1. Посмотрите на классы хранилища

```bash
kubectl get sc
kubectl describe sc standard | head -15
```

Класс `standard` (default), provisioner `k8s.io/minikube-hostpath`.

### Шаг 2. Создайте только PVC

Заполните пропуски в `templates/pvc-dynamic.yaml` (без поля
storageClassName — сработает класс по умолчанию) и примените:

```bash
kubectl apply -f templates/pvc-dynamic.yaml
kubectl get pvc -n demo
kubectl get pv
```

PVC сразу `Bound`: provisioner создал новый PV автоматически.
Никакого `templates/pv.yaml` на этот раз не было.

### Шаг 3. Посмотрите на новый PV

```bash
kubectl get pv -o custom-columns=NAME:.metadata.name,CLAIM:.spec.claimRef.name,POLICY:.spec.persistentVolumeReclaimPolicy
```

Reclaim policy — `Delete`.

### Шаг 4. Удалите PVC и посмотрите на PV

```bash
kubectl delete pvc data-dynamic -n demo
kubectl get pv
```

PV исчез вместе с заявкой — сравните с заданием 5.

### Шаг 5. Подумайте и ответьте письменно

1. Кто и когда создал PV в этот раз?
2. Чем поведение при удалении отличается от задания 5 и почему
   так задумано?
3. Что будет, если в PVC указать `storageClassName: fast-ssd`,
   которого нет в кластере? (Не пробуйте удалять потом namespace —
   это поломка из задания 11.)

## Что сдать в отчёте

Таблица PV/PVC после шага 2, ответы из шага 5.
