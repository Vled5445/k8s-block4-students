# Инструкция. Задание 5 — Reclaim policy: что с данными после удаления PVC

**Цель:** понять судьбу данных при Retain и Delete.

---

## Ход работы

### Шаг 1. Удалите под и PVC

```bash
kubectl delete deployment calc-app -n demo
kubectl delete pvc data-pvc -n demo
kubectl get pv
kubectl get pvc -n demo
```

PVC исчез, но PV остался — в статусе `Released`.

### Шаг 2. Проверьте данные

```bash
minikube ssh -- sudo cat /mnt/pv-data/history.log
```

Файл на месте: policy `Retain` сохранила и PV, и данные.

### Шаг 3. Попробуйте привязать заново

```bash
kubectl apply -f templates/pvc.yaml
kubectl get pvc -n demo
```

PVC висит в `Pending`, хотя PV с подходящими параметрами существует.

### Шаг 4. Подумайте и ответьте письменно

1. Почему Released-PV не привязывается к новому PVC?
   (Подсказка: посмотрите `kubectl get pv` — колонка CLAIM; защита
   от чего такая?)
2. Как «вернуть» такой PV в строй? (Подсказка: `kubectl edit pv` —
   что там лишнего?)
3. Какая policy у динамических PV из StorageClass по умолчанию
   и почему? (Увидите в задании 6.)

## Что сдать в отчёте

Вывод `kubectl get pv` со статусом Released, ответы из шага 4.
