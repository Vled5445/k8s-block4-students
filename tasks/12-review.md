# Инструкция. Задание 12 — Разбор и финальный челлендж

**Цель:** собрать всё вместе и закрепить.

---

## Часть 1. Разбор инцидента (устно/письменно)

1. На каких трёх уровнях прячутся проблемы хранения? В каком
   порядке вы их искали?
2. Какая команда информативнее для Pending-PVC: `get` или
   `describe`? Почему?
3. Как отличить «данные пропали» от «данные пишутся не туда»?

## Часть 2. Финальный челлендж (20–25 минут)

С чистого листа поднимите «надёжный калькулятор»:

- StatefulSet `calc`, 2 реплики, образ `calc-app:v4`;
- headless Service `calc-headless`;
- у каждого пода свой PVC на 100 МиБ (динамический, класс
  standard) примонтирован в `/data`;
- liveness-проба на `/health` (блок 3!).

Критерии приёмки:

```bash
kubectl get pods,pvc -n demo                     # calc-0, calc-1 Ready; 2 PVC Bound
kubectl port-forward calc-1 5000:5000 -n demo &
curl "http://localhost:5000/calc?op=mul&a=7&b=7"
kubectl delete pod calc-1 -n demo
kubectl wait --for=condition=Ready pod/calc-1 -n demo --timeout=60s
kubectl port-forward calc-1 5000:5000 -n demo &
curl -s http://localhost:5000/stats | grep count # count = 1
```

## Часть 3. Челлендж со звёздочкой (если осталось время)

Поднимите настоящую PostgreSQL в StatefulSet (потребуется интернет
для образа `postgres:16`): secret с паролем (блок 2!), PVC на
1 ГиБ, проверка, что данные переживают `kubectl delete pod`.

## Часть 4. Вопросы на выход

1. emptyDir vs hostPath: время жизни?
2. Кто кого заказывает: PVC → PV или наоборот?
3. Retain vs Delete?
4. RWO ограничивает под или узел?
5. Три свойства StatefulSet сверх Deployment?
6. Почему PVC переживают StatefulSet?

## Что сдать в отчёте

Манифесты челленджа + вывод критериев приёмки.
