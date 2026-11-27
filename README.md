# Kubernetes. Блок 4 — Хранение данных

Лабораторная по мотивам блока 4 курса: Volumes (emptyDir, hostPath),
PersistentVolume / PersistentVolumeClaim, StorageClass, StatefulSet.
Приложение хранит историю вычислений, и данные переживают
пересоздание подов.

**Предусловие:** пройдены блоки 1–3 (Deployment, Service, пробы,
kubectl, minikube работает).

## Как работать

1. Задания — в `tasks/`, по порядку: `00-setup` … `12-review`.
2. В каждом задании — шаги и контрольные точки. Пропуски
   `<ВПИШИТЕ ...>` в шаблонах из `templates/` заполняете сами.
3. Многие задания просят сначала подумать и ответить, потом чинить —
   не пропускайте эти места, они и есть суть.
4. `slides.html` — презентация с теорией и схемами (открыть в браузере).
5. По каждому заданию в конце написано, что сдать в отчёт.

## Карта заданий

| № | Тема |
|---|---|
| 00 | Проверка окружения, образ v4 |
| 01 | Деплой без тома: данные умирают с подом |
| 02 | emptyDir: переживает рестарт, не переживает под |
| 03 | hostPath: данные на узле |
| 04 | PV + PVC: заказываем хранилище |
| 05 | Reclaim policy: что с данными после удаления PVC |
| 06 | StorageClass: динамическое провижинирование |
| 07 | Access modes: RWO/ROX/RWX |
| 08 | Почему Deployment не подходит для stateful |
| 09 | StatefulSet: у каждого пода свой диск |
| 10 | Стабильная идентичность: имена, DNS, данные |
| 11 | Инцидент: «данные пропали» |
| 12 | Разбор и финальный челлендж |

## Демо-приложение

`app/` — калькулятор v4 (Flask): `GET /calc?op=mul&a=6&b=7` пишет
строку в историю, `GET /history` показывает последние 20 записей,
`GET /stats` — hostname пода, путь к файлу и число записей.
История хранится в `$DATA_DIR/history.log` (по умолчанию `/data`).
Порт 5000.

## Если что-то не работает

- `minikube` не отвечает → `minikube start --driver=docker`.
- `ImagePullBackOff` / `ErrImageNeverPull` → образ не загружен в
  minikube: `docker build -t calc-app:v4 app/ && minikube image load calc-app:v4`.
- Pod висит в Pending, в Events про PVC → смотреть
  `kubectl describe pvc NAME -n demo`: нет ли опечатки в
  storageClassName / accessModes.
- Посмотреть данные на узле: `minikube ssh -- sudo ls -la /mnt/data`.
- Полный сброс: `kubectl delete namespace demo` (и создать заново);
  hostPath-данные на узле останутся — чистятся через `minikube ssh`.
