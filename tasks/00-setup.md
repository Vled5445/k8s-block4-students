# Инструкция. Задание 0 — проверка окружения

**Цель:** убедиться, что кластер жив, и собрать образ v4
(калькулятор с историей вычислений).

---

## Шаги

```bash
kubectl get nodes                          # minikube Ready
kubectl get pods -A | head                 # системные поды живы
```

Сборка и загрузка образа v4 (из папки блока 4):

```bash
docker build -t calc-app:v4 app/
minikube image load calc-app:v4
kubectl create namespace demo              # если не существует
kubectl get sc                             # увидеть StorageClass "standard"
```

✔ **Контрольная точка:** `minikube image ls | grep calc-app` показывает
`v4`; `kubectl get sc` показывает `standard (default)`.

## Частые проблемы

| Симптом | Решение |
|---|---|
| кластер остановлен | `minikube start --driver=docker` |
| нет StorageClass | `minikube addons enable default-storageclass storage-provisioner` |
| образ не собирается | вы в папке блока 4? там должен быть `app/` |
