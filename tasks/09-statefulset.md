# Инструкция. Задание 9 — StatefulSet: у каждого пода свой диск

**Цель:** поднять StatefulSet и увидеть volumeClaimTemplates
в действии.

---

## Ход работы

### Шаг 1. Создайте headless Service

Заполните пропуски в `templates/service-headless.yaml`
(`clusterIP: None`) и примените:

```bash
kubectl apply -f templates/service-headless.yaml
kubectl get svc -n demo
```

### Шаг 2. Создайте StatefulSet

Заполните пропуски в `templates/statefulset.yaml` (3 реплики,
`serviceName` на headless-сервис, `volumeClaimTemplates` — 100 МиБ)
и примените:

```bash
kubectl apply -f templates/statefulset.yaml
kubectl get pods -n demo -w
```

Смотрите на порядок: `calc-0` становится Ready, потом стартует
`calc-1`, потом `calc-2`. Строго по очереди.

### Шаг 3. Посмотрите, что натворил volumeClaimTemplates

```bash
kubectl get pvc -n demo
```

Три PVC вида `data-calc-0`, `data-calc-1`, `data-calc-2` —
по одному на под, созданы автоматически.

### Шаг 4. Запишите в каждый под

```bash
kubectl port-forward calc-0 5001:5000 -n demo &
curl "http://localhost:5001/calc?op=add&a=100&b=0"   # в calc-0
kubectl port-forward calc-2 5002:5000 -n demo &
curl "http://localhost:5002/calc?op=add&a=200&b=0"   # в calc-2
curl -s http://localhost:5001/stats | grep count     # 1
curl -s http://localhost:5002/stats | grep count     # 1 — свой счётчик!
```

У каждого пода своя история — диски разные.

### Шаг 5. Подумайте и ответьте письменно

1. Откуда взялись три PVC, если мы создавали только StatefulSet?
2. Что в имени PVC связывает его с конкретным подом?
3. Почему поды стартовали по очереди? Когда это важно?

## Что сдать в отчёте

Вывод `kubectl get pods,pvc`, ответы из шага 5.
