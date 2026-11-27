# Инструкция. Задание 1 — Деплой без тома: данные умирают с подом

**Цель:** зафиксировать исходную проблему: файловая система
контейнера эфемерна.

---

## Ход работы

### Шаг 1. Задеплойте приложение без тома

Заполните пропуски в `templates/deployment-v4.yaml` и примените:

```bash
kubectl apply -f templates/deployment-v4.yaml
kubectl rollout status deployment/calc-app -n demo
kubectl port-forward deployment/calc-app 5000:5000 -n demo &
```

### Шаг 2. Накопите историю

```bash
curl "http://localhost:5000/calc?op=add&a=2&b=2"
curl "http://localhost:5000/calc?op=mul&a=6&b=7"
curl "http://localhost:5000/calc?op=div&a=10&b=4"
curl http://localhost:5000/stats
```

Запишите `count` и `hostname`.

### Шаг 3. Пересоздайте под

```bash
kubectl delete pod -l app=calc-app -n demo
kubectl rollout status deployment/calc-app -n demo
curl http://localhost:5000/stats
curl http://localhost:5000/history
```

`count` снова 0, hostname другой — истории нет.

### Шаг 4. Подумайте и ответьте письменно

1. Где физически лежал `history.log`? Что с ним случилось?
2. Переживёт ли файл `kubectl delete pod`? А обновление образа
   (rolling update)? Почему?
3. Файл в поде умирает в двух случаях: рестарт контейнера и
   удаление пода. Это одно и то же или разные механизмы?

## Что сдать в отчёте

Два вывода `/stats` (до и после удаления пода), ответы из шага 4.
