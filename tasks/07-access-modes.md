# Инструкция. Задание 7 — Access modes: RWO/ROX/RWX

**Цель:** понять, что именно ограничивает каждый режим доступа,
и разрушить популярное заблуждение про RWO.

---

## Ход работы

### Шаг 1. Вспомните таблицу

| Режим | Смысл |
|---|---|
| ReadWriteOnce (RWO) | чтение-запись, один **узел** |
| ReadOnlyMany (ROX) | чтение, много узлов |
| ReadWriteMany (RWX) | чтение-запись, много узлов |

### Шаг 2. Эксперимент: два пода на одном PVC

```bash
kubectl apply -f templates/pvc-dynamic.yaml    # data-dynamic, RWO
kubectl apply -f templates/deployment-pvc.yaml # ссылается на data-dynamic?
```

Поправьте в `templates/deployment-pvc.yaml` имя claim на
`data-dynamic`, поставьте `replicas: 2`, примените:

```bash
kubectl apply -f templates/deployment-pvc.yaml
kubectl get pods -n demo -o wide
```

Оба пода Running — оба примонтировали один RWO-том.

### Шаг 3. Посмотрите на запись с двух подов

```bash
kubectl port-forward deployment/calc-app 5000:5000 -n demo &
for i in 1 2 3 4 5 6; do curl -s "http://localhost:5000/calc?op=add&a=1&b=$i"; echo; done
curl -s http://localhost:5000/history | python3 -m json.tool | grep hostname
```

В истории строки от РАЗНЫХ подов — в одном файле.

### Шаг 4. Подумайте и ответьте письменно

1. RWO сработал на двух подах — почему? Что именно означает «Once»
   в ReadWriteOnce?
2. Когда тот же эксперимент упадёт с ошибкой `Multi-Attach`?
   (Подсказка: облачный диск + два узла.)
3. Почему одновременная запись двух приложений в один файл —
   плохая идея, даже когда технически работает?

## Что сдать в отчёте

Вывод истории с разными hostname, ответы из шага 4.
