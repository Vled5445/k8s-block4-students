# Инструкция. Задание 4 — PV + PVC: заказываем хранилище

**Цель:** пройти полную цепочку PV → PVC → Pod и понять, кто
кого «заказывает».

---

## Ход работы

### Шаг 1. Создайте PV (роль «администратор»)

Заполните пропуски в `templates/pv.yaml` (1 ГиБ, RWO, hostPath
`/mnt/pv-data`, policy Retain) и примените:

```bash
kubectl apply -f templates/pv.yaml
kubectl get pv
```

### Шаг 2. Создайте PVC (роль «разработчик»)

Заполните пропуски в `templates/pvc.yaml` (заявка: 1 ГиБ, RWO)
и примените:

```bash
kubectl apply -f templates/pvc.yaml
kubectl get pvc -n demo
kubectl get pv
```

PVC и PV должны перейти в статус `Bound` — заявка удовлетворена.

### Шаг 3. Примонтируйте PVC в под

Заполните пропуски в `templates/deployment-pvc.yaml`
(том ссылается на PVC по имени) и примените:

```bash
kubectl apply -f templates/deployment-pvc.yaml
kubectl rollout status deployment/calc-app -n demo
kubectl port-forward deployment/calc-app 5000:5000 -n demo &
curl "http://localhost:5000/calc?op=sub&a=10&b=3"
curl http://localhost:5000/stats
```

### Шаг 4. Подумайте и ответьте письменно

1. Кто из пары PV/PVC описывает «железо», а кто — «заявку»?
2. По каким критериям Kubernetes связал ваш PVC именно с этим PV?
   Что было бы, проси PVC 10 ГиБ?
3. Зачем вообще два объекта, почему не смонтировать PV напрямую
   в под? (Подумайте о namespace и о разделении ролей.)

Оставьте PV/PVC — в задании 5 будем их удалять.

## Что сдать в отчёте

Вывод `kubectl get pv,pvc` со статусом Bound, ответы из шага 4.
