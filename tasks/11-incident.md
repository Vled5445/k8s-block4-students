# Инструкция. Задание 11 — Инцидент: «данные пропали»

**Цель:** отработать диагностику проблем хранения: от симптома
к причине.

---

## Легенда

Команда выкатила «калькулятор с историей» в прод (манифесты —
`templates/broken/`, их ставит преподаватель или вы сами, не
подглядывая). Жалобы: «приложение не стартует», а у того, что
стартовало — «история не сохраняется».

## Ход работы

### Шаг 1. Зафиксируйте симптомы

```bash
kubectl get pods -n demo
kubectl get pvc -n demo
kubectl describe pod -l app=calc-app -n demo | grep -A8 Events
kubectl describe pvc -n demo | grep -A5 Events
```

Запишите всё необычное: статусы подов, статусы PVC, события.

### Шаг 2. Найдите ТРИ независимые поломки

Их три, на трёх разных уровнях: **заявка** (PVC), **объект**
(StatefulSet/Service) и **монтирование** (куда попадает том).
Для каждой запишите:

- симптом (что видно в kubectl);
- причина (какая строка манифеста);
- как проверить, что починили.

Подсказка по порядку диагностики: сначала PVC (Bound?),
потом под (стартует?), потом данные (пишутся в том?).

### Шаг 3. Проверка после починки

```bash
kubectl get pods,pvc -n demo                       # всё Running/Bound
kubectl port-forward calc-0 5000:5000 -n demo &
curl "http://localhost:5000/calc?op=add&a=5&b=5"
kubectl delete pod calc-0 -n demo
kubectl wait --for=condition=Ready pod/calc-0 -n demo --timeout=60s
kubectl port-forward calc-0 5000:5000 -n demo &
curl -s http://localhost:5000/stats | grep count   # count = 1
```

## Что сдать в отчёте

Три поломки в формате «симптом → причина → фикс».
