# Инструкция. Задание 2 — emptyDir: переживает рестарт, не переживает под

**Цель:** увидеть границы жизни самого простого тома.

---

## Ход работы

### Шаг 1. Добавьте emptyDir

Заполните пропуски в `templates/deployment-emptydir.yaml`
(том `data` типа emptyDir примонтирован в `/data`) и примените:

```bash
kubectl apply -f templates/deployment-emptydir.yaml
kubectl rollout status deployment/calc-app -n demo
kubectl port-forward deployment/calc-app 5000:5000 -n demo &
```

### Шаг 2. Проверка 1: рестарт контейнера

```bash
curl "http://localhost:5000/calc?op=add&a=1&b=1"
curl http://localhost:5000/crash          # процесс умирает, kubelet перезапускает
sleep 5
curl http://localhost:5000/stats
```

История на месте (`count` ≥ 1). Посмотрите имя пода и RESTARTS.

### Шаг 3. Проверка 2: удаление пода

```bash
kubectl delete pod -l app=calc-app -n demo
kubectl rollout status deployment/calc-app -n demo
curl http://localhost:5000/stats
```

История пропала (`count` = 0).

### Шаг 4. Подумайте и ответьте письменно

1. Почему emptyDir пережил `/crash`, но не пережил удаление пода?
   К чему привязана его жизнь?
2. Для каких данных emptyDir — правильный выбор? Приведите два
   примера.
3. Что будет с emptyDir при rolling update?

## Что сдать в отчёте

Результаты двух проверок (count до/после), ответы из шага 4.
