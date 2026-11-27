# Инструкция. Задание 10 — Стабильная идентичность: имя, DNS, данные

**Цель:** убедиться, что под в StatefulSet «воскресает» с тем же
именем, адресом и данными.

---

## Ход работы

### Шаг 1. Удалите calc-1

```bash
kubectl delete pod calc-1 -n demo
kubectl get pods -n demo -w
```

Поднимается под с тем же именем `calc-1` — сравните с заданием 8,
где суффикс менялся.

### Шаг 2. Проверьте DNS

```bash
kubectl run -it --rm debug --image=calc-app:v4 --image-pull-policy=Never -n demo --restart=Never -- python -c "
import socket
for i in range(3):
    print(f'calc-{i}.calc-headless.demo.svc.cluster.local',
          socket.gethostbyname(f'calc-{i}.calc-headless.demo.svc.cluster.local'))
"
```

Каждое имя `calc-N.calc-headless...` резолвится в IP своего пода.

### Шаг 3. Проверьте данные пересозданного пода

```bash
kubectl port-forward calc-1 5001:5000 -n demo &
curl "http://localhost:5001/calc?op=add&a=1&b=1"     # запись №1
kubectl delete pod calc-1 -n demo
kubectl wait --for=condition=Ready pod/calc-1 -n demo --timeout=60s
kubectl port-forward calc-1 5001:5000 -n demo &
curl -s http://localhost:5001/stats | grep count     # count = 1 — история на месте!
```

Под новый, имя старое, PVC тот же, данные целы.

### Шаг 4. Удалите StatefulSet — и проверьте PVC

```bash
kubectl delete statefulset calc -n demo
kubectl get pods -n demo          # поды ушли
kubectl get pvc -n demo           # а PVC остались!
```

### Шаг 5. Подумайте и ответьте письменно

1. Почему данные пережили удаление самого StatefulSet? Защита от
   чего это?
2. Что связывает под `calc-1` именно с PVC `data-calc-1`, даже
   после полного пересоздания?
3. Чем DNS-имя `calc-0.calc-headless...` отличается от адреса
   обычного ClusterIP-сервиса? Кому оно важно (подсказка: реплики
   БД)?

Не удаляйте PVC — они пригодятся в челлендж-разборе.

## Что сдать в отчёте

Вывод `/stats` до и после пересоздания calc-1, ответы из шага 5.
