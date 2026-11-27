# Инструкция. Задание 3 — hostPath: данные на узле

**Цель:** данные переживают под, но привязаны к конкретной машине.

---

## Ход работы

### Шаг 1. Примонтируйте каталог узла

Заполните пропуски в `templates/deployment-hostpath.yaml`
(том типа hostPath `/mnt/data`) и примените:

```bash
kubectl apply -f templates/deployment-hostpath.yaml
kubectl rollout status deployment/calc-app -n demo
kubectl port-forward deployment/calc-app 5000:5000 -n demo &
curl "http://localhost:5000/calc?op=mul&a=3&b=3"
curl http://localhost:5000/stats          # count = 1
```

### Шаг 2. Удалите под

```bash
kubectl delete pod -l app=calc-app -n demo
kubectl rollout status deployment/calc-app -n demo
curl http://localhost:5000/stats
```

История на месте. Новый под видит старый файл.

### Шаг 3. Загляните на узел

```bash
minikube ssh -- sudo cat /mnt/data/history.log
```

Тот самый файл, что пишет приложение, — лежит на файловой системе
виртуальной машины minikube.

### Шаг 4. Подумайте и ответьте письменно

1. Почему данные пережили удаление пода?
2. В minikube один узел. Представьте кластер из трёх узлов: под
   удалили, планировщик поставил новый на ДРУГОЙ узел. Что увидит
   приложение в `/data`?
3. Почему hostPath считается небезопасным для приложений в бою?
   Для каких задач он всё же уместен?

## Что сдать в отчёте

Вывод `/stats` после пересоздания, ответы из шага 4.
