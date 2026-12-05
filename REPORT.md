# Блок 4. Хранение данных в Kubernetes

Выполнил: Подсадный Владислав. Среда: minikube, образ `calc-app:v4`. Для опытов использованы пространства `lab-vlad-4` и `lab-vlad-4-incident`, отдельные от объектов первой лабораторной. Результаты команд сохранены в `evidence/`, манифесты — в `solution/`.

## 0–3. Время жизни данных

Образ v4 собран и загружен в minikube. В Deployment без тома после записи число записей было 1, после удаления созданного Pod и создания нового — 0. Запись находилась в файловом слое контейнера, который живёт до его удаления.

С `emptyDir` запись сохранилась при падении и перезапуске контейнера в том же Pod, но после удаления Pod счётчик стал 0. `emptyDir` живёт столько же, сколько Pod на узле; подходит для временного кэша или промежуточных файлов. При rolling update новый Pod получает свой новый emptyDir.

С `hostPath` запись сохранилась после пересоздания Pod, потому что каталог `/mnt/lab-vlad-block4` находится на узле. При переносе на другой узел локальный каталог может быть пустым или другим. В production hostPath повышает зависимость от узла и даёт доступ к его файловой системе; уместен для некоторых системных агентов при контролируемых правах. Все три опыта и результаты счётчиков — [в одном журнале](#file-0).

## 4–7. PV, PVC, StorageClass и режимы доступа

Статический PV объёмом 1 Gi и PVC с RWO связались в `Bound`; отдельно созданный динамический PVC получил PV от StorageClass `standard` ([вывод](#file-1)). PV описывает предоставленный ресурс, PVC — заявку конкретного namespace. При подборе учитываются объём, режимы доступа, StorageClass и ограничения привязки; 10 Gi не поместятся в PV на 1 Gi. Разделение позволяет разработчику запрашивать ресурс без прямой привязки к его устройству.

После удаления созданных для опыта Deployment и PVC статический PV с `Retain` перешёл в `Released` ([вывод](#file-4)), а история осталась в каталоге узла ([файл](#file-5)). ClaimRef хранит ссылку на старую заявку, чтобы не передать её данные автоматически другому потребителю; повторное использование требует административной процедуры с проверкой данных и освобождением claimRef. Повторное связывание проверено: новая заявка сначала осталась Pending, а после освобождения claimRef том снова перешёл в Bound ([до](#file-3), [после](#file-2)).

Динамический provisioner создал отдельный PV с политикой `Delete` ([до](#file-7)); после удаления пустой учебной PVC PV больше не найден ([после](#file-6)). При несуществующем классе PVC остаётся Pending с событием ProvisioningFailed.

RWO означает чтение и запись с одного **узла**, а не одним Pod. Два Pod на одном minikube-узле записали в общую историю с разными hostname ([вывод](#file-9)). На разных узлах конкретный провайдер может отклонить подключение как Multi-Attach. Доступность общего файла не обеспечивает безопасность параллельной записи. ROX — чтение с нескольких узлов, RWX — чтение/запись с нескольких узлов при поддержке хранилища.

## 8–10. StatefulSet

Deployment даёт взаимозаменяемые Pod со случайными суффиксами; адрес отдельной реплики после пересоздания нестабилен. Несколько экземпляров PostgreSQL нельзя просто направить в один каталог: данные и блокировки могут конфликтовать. Для stateful-нагрузки важны устойчивая идентичность, отдельный том на реплику и управляемый порядок старта/остановки.

У StatefulSet `calc` три Pod и три разных PVC `data-calc-0/1/2`, все Bound ([вывод](#file-10)). PVC созданы из `volumeClaimTemplates`; имя объединяет имя шаблона, StatefulSet и ordinal. Создание по умолчанию идёт последовательно, что полезно при упорядоченной инициализации реплик.

После записи в `calc-1` Pod был удалён и создан заново с тем же именем. История на его PVC сохранилась: [до](#file-12), [после](#file-11). Имена `calc-N.calc-headless.lab-vlad-4.svc.cluster.local` разрешились в адреса отдельных Pod ([вывод](#file-13)). Обычный ClusterIP даёт общую точку входа, headless DNS позволяет адресовать отдельные реплики. При удалении учебного StatefulSet его PVC сохранились в состоянии Bound; StatefulSet затем был восстановлен ([до](#file-15), [после](#file-14)).

## 11. Инцидент «данные пропали»

| Симптом / проверка | Причина | Исправление |
|---|---|---|
| PVC Pending, `describe pvc` показывает ProvisioningFailed | StorageClass `fast-ssd` отсутствует | рабочий класс `standard` |
| headless Service не выбирает Pod | selector `app=calc-app`, а Pod имеет `app=calc` | выровнять selector и labels |
| приложение пишет вне примонтированного тома | том в `/var/data`, приложение использует `/data` | монтировать PVC в `/data` или согласовать DATA_DIR |

[Состояние до](#file-17), [события PVC](#file-18), [после исправления](#file-16). Для смены immutable-параметров шаблона удалены только созданные пустые StatefulSet и PVC. Диагностика: сначала `describe pvc` и события, затем состояние Pod/Service, после старта — путь файла и точки монтирования.

## 12. Финальная проверка

В отдельном пространстве исправленный стенд состоит из двух Pod, headless Service, PVC на 100 MiB для каждого и liveness на `/health` ([манифест](#file-27)). `calc-1` вычислил 49, после пересоздания сохранил одну запись ([до](#file-20), [после](#file-19)).

Дополнительный челлендж с настоящей PostgreSQL 16 выполнен в отдельном StatefulSet с учебным Secret и PVC на 1 GiB: запись `1 | saved` сохранилась после пересоздания Pod ([до](#file-22), [после](#file-21); [манифест](#file-28)). Пароль в манифесте — только учебный.


---

## Манифесты и результаты проверок

<a id="file-0"></a>

### evidence/01-03-storage.txt

```
=== ephemeral ===
{"count":0,"data_dir":"/data","file_exists":false,"history_file":"/data/history.log","hostname":"ephemeral-8546b8b8bd-hf82n"}

{"hostname":"ephemeral-8546b8b8bd-hf82n","result":2.0}

{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"ephemeral-8546b8b8bd-hf82n"}

pod "ephemeral-8546b8b8bd-hf82n" deleted from lab-vlad-4 namespace
{"count":0,"data_dir":"/data","file_exists":false,"history_file":"/data/history.log","hostname":"ephemeral-8546b8b8bd-6xdq9"}

old=ephemeral-8546b8b8bd-hf82n new=ephemeral-8546b8b8bd-6xdq9
{"count":0,"data_dir":"/data","file_exists":false,"history_file":"/data/history.log","hostname":"ephemeral-8546b8b8bd-6xdq9"}

=== emptydir ===
{"count":0,"data_dir":"/data","file_exists":false,"history_file":"/data/history.log","hostname":"emptydir-667f8fd94d-9rqqt"}

{"hostname":"emptydir-667f8fd94d-9rqqt","result":2.0}

{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"emptydir-667f8fd94d-9rqqt"}

command terminated with exit code 137
{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"emptydir-667f8fd94d-9rqqt"}

restarts=1
pod "emptydir-667f8fd94d-9rqqt" deleted from lab-vlad-4 namespace
{"count":0,"data_dir":"/data","file_exists":false,"history_file":"/data/history.log","hostname":"emptydir-667f8fd94d-ggvnz"}

old=emptydir-667f8fd94d-9rqqt new=emptydir-667f8fd94d-ggvnz
{"count":0,"data_dir":"/data","file_exists":false,"history_file":"/data/history.log","hostname":"emptydir-667f8fd94d-ggvnz"}

=== hostpath ===
{"count":0,"data_dir":"/data","file_exists":false,"history_file":"/data/history.log","hostname":"hostpath-5b75bc76b4-2xgdv"}

{"hostname":"hostpath-5b75bc76b4-2xgdv","result":2.0}

{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"hostpath-5b75bc76b4-2xgdv"}

pod "hostpath-5b75bc76b4-2xgdv" deleted from lab-vlad-4 namespace
{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"hostpath-5b75bc76b4-prtn5"}

old=hostpath-5b75bc76b4-2xgdv new=hostpath-5b75bc76b4-prtn5
{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"hostpath-5b75bc76b4-prtn5"}


```

<a id="file-1"></a>

### evidence/04-07-pvc.txt

```
NAME                              READY   STATUS        RESTARTS   AGE     IP            NODE       NOMINATED NODE   READINESS GATES
pod/calc-0                        1/1     Running       0          5m27s   10.244.0.25   minikube   <none>           <none>
pod/calc-1                        1/1     Running       0          4m27s   10.244.0.28   minikube   <none>           <none>
pod/calc-2                        1/1     Running       0          5m25s   10.244.0.27   minikube   <none>           <none>
pod/emptydir-667f8fd94d-ggvnz     1/1     Running       0          58s     10.244.0.34   minikube   <none>           <none>
pod/ephemeral-8546b8b8bd-6xdq9    1/1     Running       0          95s     10.244.0.33   minikube   <none>           <none>
pod/hostpath-5b75bc76b4-2xgdv     1/1     Terminating   0          3m3s    10.244.0.32   minikube   <none>           <none>
pod/hostpath-5b75bc76b4-prtn5     1/1     Running       0          25s     10.244.0.35   minikube   <none>           <none>
pod/pv-dynamic-77cf9b776d-85ccf   1/1     Running       0          1s      10.244.0.38   minikube   <none>           <none>
pod/pv-dynamic-77cf9b776d-9v48d   1/1     Running       0          1s      10.244.0.37   minikube   <none>           <none>
pod/pv-static-785898ff9c-s2qkm    1/1     Running       0          1s      10.244.0.36   minikube   <none>           <none>

NAME                                 STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE     VOLUMEMODE
persistentvolumeclaim/data-calc-0    Bound    pvc-3d2dd45d-b02a-4989-b7ff-9a34de534d75   100Mi      RWO            standard       <unset>                 5m27s   Filesystem
persistentvolumeclaim/data-calc-1    Bound    pvc-f9b97574-e6f5-4430-9169-b92124cdc8b8   100Mi      RWO            standard       <unset>                 5m26s   Filesystem
persistentvolumeclaim/data-calc-2    Bound    pvc-c9ae8958-7e7a-4d02-959b-328a2d951cde   100Mi      RWO            standard       <unset>                 5m25s   Filesystem
persistentvolumeclaim/data-dynamic   Bound    pvc-731b7a49-d74b-4e56-8f39-fe5a9aaab2ad   100Mi      RWO            standard       <unset>                 15s     Filesystem
persistentvolumeclaim/data-pvc       Bound    vlad-block4-static-pv                      1Gi        RWO                           <unset>                 15s     Filesystem

```

<a id="file-2"></a>

### evidence/05-rebind-bound.txt

```
NAME                    CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                 STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE     VOLUMEMODE
vlad-block4-static-pv   1Gi        RWO            Retain           Bound    lab-vlad-4/data-pvc                  <unset>                          2d11h   Filesystem

```

<a id="file-3"></a>

### evidence/05-rebind-pending.txt

```
NAME       STATUS    VOLUME                  CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE   VOLUMEMODE
data-pvc   Pending   vlad-block4-static-pv   0                                        <unset>                 0s    Filesystem

```

<a id="file-4"></a>

### evidence/05-retain.txt

```
NAME                    CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM                 STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE     VOLUMEMODE
vlad-block4-static-pv   1Gi        RWO            Retain           Released   lab-vlad-4/data-pvc                  <unset>                          3m18s   Filesystem

```

<a id="file-5"></a>

### evidence/05-retained-data.txt

```
2026-12-02T19:29:03 pv-static-785898ff9c-s2qkm add 5.0 2.0 = 7.0

```

<a id="file-6"></a>

### evidence/06-dynamic-after.txt

```

```

<a id="file-7"></a>

### evidence/06-dynamic-before.txt

```
NAME                                       PHASE   POLICY
pvc-3025dcdf-7bf5-4e97-8c87-281fff520514   Bound   Delete

```

<a id="file-8"></a>

### evidence/06-dynamic-deleted.txt

```

```

<a id="file-9"></a>

### evidence/07-rwo-history.txt

```
{"count":2,"last":["2026-12-02T19:29:48 pv-dynamic-77cf9b776d-85ccf add 3.0 4.0 = 7.0","2026-12-02T19:29:49 pv-dynamic-77cf9b776d-9v48d add 3.0 4.0 = 7.0"]}


```

<a id="file-10"></a>

### evidence/09-pods-pvc.txt

```
NAME         READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
pod/calc-0   1/1     Running   0          28s   10.244.0.25   minikube   <none>           <none>
pod/calc-1   1/1     Running   0          27s   10.244.0.26   minikube   <none>           <none>
pod/calc-2   1/1     Running   0          26s   10.244.0.27   minikube   <none>           <none>

NAME                                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE   VOLUMEMODE
persistentvolumeclaim/data-calc-0   Bound    pvc-3d2dd45d-b02a-4989-b7ff-9a34de534d75   100Mi      RWO            standard       <unset>                 29s   Filesystem
persistentvolumeclaim/data-calc-1   Bound    pvc-f9b97574-e6f5-4430-9169-b92124cdc8b8   100Mi      RWO            standard       <unset>                 28s   Filesystem
persistentvolumeclaim/data-calc-2   Bound    pvc-c9ae8958-7e7a-4d02-959b-328a2d951cde   100Mi      RWO            standard       <unset>                 27s   Filesystem

```

<a id="file-11"></a>

### evidence/10-after.txt

```
{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"calc-1"}


```

<a id="file-12"></a>

### evidence/10-before.txt

```
{"hostname":"calc-1","result":2.0}

{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"calc-1"}


```

<a id="file-13"></a>

### evidence/10-dns.txt

```
calc-0.calc-headless.lab-vlad-4.svc.cluster.local 10.244.0.25
calc-1.calc-headless.lab-vlad-4.svc.cluster.local 10.244.0.28
calc-2.calc-headless.lab-vlad-4.svc.cluster.local 10.244.0.27

```

<a id="file-14"></a>

### evidence/10-pvc-after-statefulset-delete.txt

```
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE     VOLUMEMODE
data-calc-0   Bound    pvc-605069b3-6f45-40d5-be71-31c81d4d48a9   100Mi      RWO            standard       <unset>                 2d11h   Filesystem
data-calc-1   Bound    pvc-34157a8f-0c66-4758-b2ba-199ce484aa54   100Mi      RWO            standard       <unset>                 2d11h   Filesystem

```

<a id="file-15"></a>

### evidence/10-pvc-before-statefulset-delete.txt

```
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE     VOLUMEMODE
data-calc-0   Bound    pvc-605069b3-6f45-40d5-be71-31c81d4d48a9   100Mi      RWO            standard       <unset>                 2d11h   Filesystem
data-calc-1   Bound    pvc-34157a8f-0c66-4758-b2ba-199ce484aa54   100Mi      RWO            standard       <unset>                 2d11h   Filesystem

```

<a id="file-16"></a>

### evidence/11-incident-after.txt

```
NAME         READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
pod/calc-0   1/1     Running   0          2s    10.244.0.51   minikube   <none>           <none>
pod/calc-1   1/1     Running   0          1s    10.244.0.52   minikube   <none>           <none>

NAME                                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE   VOLUMEMODE
persistentvolumeclaim/data-calc-0   Bound    pvc-605069b3-6f45-40d5-be71-31c81d4d48a9   100Mi      RWO            standard       <unset>                 2s    Filesystem
persistentvolumeclaim/data-calc-1   Bound    pvc-34157a8f-0c66-4758-b2ba-199ce484aa54   100Mi      RWO            standard       <unset>                 1s    Filesystem

NAME                    TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE   SELECTOR
service/calc-headless   ClusterIP   None         <none>        80/TCP    16s   app=calc

```

<a id="file-17"></a>

### evidence/11-incident-before.txt

```
NAME         READY   STATUS    RESTARTS   AGE   IP       NODE     NOMINATED NODE   READINESS GATES
pod/calc-0   0/1     Pending   0          0s    <none>   <none>   <none>           <none>

NAME                                STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE   VOLUMEMODE
persistentvolumeclaim/data-calc-0   Pending                                      fast-ssd       <unset>                 0s    Filesystem

NAME                    TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE   SELECTOR
service/calc-headless   ClusterIP   None         <none>        80/TCP    0s    app=calc-app

```

<a id="file-18"></a>

### evidence/11-pvc-events.txt

```
Namespace:     lab-vlad-4-incident
StorageClass:  fast-ssd
Status:        Pending
Volume:        
Labels:        app=calc
Annotations:   <none>
Finalizers:    [kubernetes.io/pvc-protection]
Capacity:      
Access Modes:  
VolumeMode:    Filesystem
Used By:       calc-0
Events:
  Type     Reason              Age   From                         Message
  ----     ------              ----  ----                         -------
  Warning  ProvisioningFailed  0s    persistentvolume-controller  storageclass.storage.k8s.io "fast-ssd" not found

```

<a id="file-19"></a>

### evidence/12-final-after.txt

```
{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"calc-1"}


```

<a id="file-20"></a>

### evidence/12-final-before.txt

```
{"hostname":"calc-1","result":49.0}

{"count":1,"data_dir":"/data","file_exists":true,"history_file":"/data/history.log","hostname":"calc-1"}


```

<a id="file-21"></a>

### evidence/12-postgres-after.txt

```
 id | message 
----+---------
  1 | saved
(1 row)


```

<a id="file-22"></a>

### evidence/12-postgres-before.txt

```
CREATE TABLE
INSERT 0 1
 id | message 
----+---------
  1 | saved
(1 row)


```

<a id="file-23"></a>

### solution/check-storage.sh

```
#!/bin/bash
set -eu
ns=lab-vlad-4
call() { kubectl exec -n "$ns" "$1" -- python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000/$2',timeout=3).read().decode())"; }
wait_app() { for i in $(seq 1 40); do if call "$1" stats 2>/dev/null; then return 0; fi; sleep 2; done; return 1; }
for app in ephemeral emptydir hostpath; do
  echo "=== $app ==="
  pod=$(kubectl get pods -n "$ns" -l "app=$app" -o jsonpath='{.items[0].metadata.name}')
  wait_app "$pod"
  call "$pod" 'calc?op=add&a=1&b=1'
  call "$pod" stats
  if [ "$app" = emptydir ]; then
    kubectl exec -n "$ns" "$pod" -- python -c 'import urllib.request; urllib.request.urlopen("http://localhost:5000/crash",timeout=3)' || true
    sleep 5
    wait_app "$pod"
    kubectl get pod "$pod" -n "$ns" -o jsonpath='restarts={.status.containerStatuses[0].restartCount}{"\n"}'
  fi
  kubectl delete pod "$pod" -n "$ns" --wait=true
  for i in $(seq 1 40); do
    newpod=$(kubectl get pods -n "$ns" -l "app=$app" -o jsonpath='{.items[0].metadata.name}')
    if [ -n "$newpod" ] && [ "$newpod" != "$pod" ] && wait_app "$newpod"; then break; fi
    sleep 2
  done
  echo "old=$pod new=$newpod"
  call "$newpod" stats
done

```

<a id="file-24"></a>

### solution/dynamic-delete.yaml

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: dynamic-delete-test, namespace: lab-vlad-4}
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 100Mi}

```

<a id="file-25"></a>

### solution/incident/01-service.yaml

```
# Инцидент, часть 1 из 2. Headless Service.
# В стеке ТРИ поломки. Не читайте файлы до диагностики через kubectl!

apiVersion: v1
kind: Service

metadata:
  name: calc-headless
  namespace: lab-vlad-4-incident

spec:
  clusterIP: None
  selector:
    app: calc-app
  ports:
    - port: 80
      targetPort: 5000

```

<a id="file-26"></a>

### solution/incident/02-statefulset.yaml

```
# Инцидент, часть 2 из 2. StatefulSet.
# В стеке ТРИ поломки (заявка / объект / монтирование).
# Не читайте файл до диагностики через kubectl!

apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: calc
  namespace: lab-vlad-4-incident

spec:
  serviceName: calc-headless
  replicas: 2
  selector:
    matchLabels:
      app: calc
  template:
    metadata:
      labels:
        app: calc
    spec:
      containers:
        - name: calc-app
          image: calc-app:v4
          imagePullPolicy: Never
          ports:
            - containerPort: 5000
          volumeMounts:
            - name: data
              mountPath: /var/data

  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        storageClassName: fast-ssd
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 100Mi

```

<a id="file-27"></a>

### solution/incident-fixed.yaml

```
apiVersion: v1
kind: Service
metadata: {name: calc-headless, namespace: lab-vlad-4-incident}
spec:
  clusterIP: None
  selector: {app: calc}
  ports: [{port: 80, targetPort: 5000}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: calc, namespace: lab-vlad-4-incident}
spec:
  serviceName: calc-headless
  replicas: 2
  selector: {matchLabels: {app: calc}}
  template:
    metadata: {labels: {app: calc}}
    spec:
      containers:
      - name: calc-app
        image: calc-app:v4
        imagePullPolicy: Never
        ports: [{containerPort: 5000}]
        volumeMounts: [{name: data, mountPath: /data}]
        livenessProbe:
          httpGet: {path: /health, port: 5000}
          initialDelaySeconds: 5
          periodSeconds: 10
  volumeClaimTemplates:
  - metadata: {name: data}
    spec:
      accessModes: [ReadWriteOnce]
      resources:
        requests: {storage: 100Mi}

```

<a id="file-28"></a>

### solution/postgres-challenge.yaml

```
apiVersion: v1
kind: Secret
metadata: {name: postgres-demo, namespace: lab-vlad-4}
type: Opaque
stringData: {password: 'lab-only-demo-password'}
---
apiVersion: v1
kind: Service
metadata: {name: postgres-headless, namespace: lab-vlad-4}
spec:
  clusterIP: None
  selector: {app: postgres-demo}
  ports: [{port: 5432, targetPort: 5432}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: postgres-demo, namespace: lab-vlad-4}
spec:
  serviceName: postgres-headless
  replicas: 1
  selector: {matchLabels: {app: postgres-demo}}
  template:
    metadata: {labels: {app: postgres-demo}}
    spec:
      containers:
      - name: postgres
        image: postgres:16
        env:
        - name: POSTGRES_PASSWORD
          valueFrom: {secretKeyRef: {name: postgres-demo, key: password}}
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        ports: [{containerPort: 5432}]
        readinessProbe:
          exec: {command: [pg_isready, -U, postgres]}
          periodSeconds: 5
        volumeMounts: [{name: data, mountPath: /var/lib/postgresql/data}]
  volumeClaimTemplates:
  - metadata: {name: data}
    spec:
      accessModes: [ReadWriteOnce]
      resources:
        requests: {storage: 1Gi}

```

<a id="file-29"></a>

### solution/pv-pvc.yaml

```
apiVersion: v1
kind: PersistentVolume
metadata: {name: vlad-block4-static-pv}
spec:
  capacity: {storage: 1Gi}
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  hostPath: {path: /mnt/lab-vlad-block4-pv, type: DirectoryOrCreate}
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: data-pvc, namespace: lab-vlad-4}
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: ""
  volumeName: vlad-block4-static-pv
  resources:
    requests: {storage: 1Gi}
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: data-dynamic, namespace: lab-vlad-4}
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 100Mi}

```

<a id="file-30"></a>

### solution/pvc-deployments.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata: {name: pv-static, namespace: lab-vlad-4}
spec:
  replicas: 1
  selector: {matchLabels: {app: pv-static}}
  template:
    metadata: {labels: {app: pv-static}}
    spec:
      containers:
      - name: calc
        image: calc-app:v4
        imagePullPolicy: Never
        volumeMounts: [{name: data, mountPath: /data}]
      volumes: [{name: data, persistentVolumeClaim: {claimName: data-pvc}}]
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: pv-dynamic, namespace: lab-vlad-4}
spec:
  replicas: 2
  selector: {matchLabels: {app: pv-dynamic}}
  template:
    metadata: {labels: {app: pv-dynamic}}
    spec:
      containers:
      - name: calc
        image: calc-app:v4
        imagePullPolicy: Never
        volumeMounts: [{name: data, mountPath: /data}]
      volumes: [{name: data, persistentVolumeClaim: {claimName: data-dynamic}}]

```

<a id="file-31"></a>

### solution/statefulset.yaml

```
apiVersion: v1
kind: Service
metadata: {name: calc-headless, namespace: lab-vlad-4}
spec:
  clusterIP: None
  selector: {app: calc}
  ports: [{port: 80, targetPort: 5000}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: calc, namespace: lab-vlad-4}
spec:
  serviceName: calc-headless
  replicas: 3
  selector: {matchLabels: {app: calc}}
  template:
    metadata: {labels: {app: calc}}
    spec:
      containers:
      - name: calc-app
        image: calc-app:v4
        imagePullPolicy: Never
        ports: [{containerPort: 5000}]
        volumeMounts: [{name: data, mountPath: /data}]
        livenessProbe:
          httpGet: {path: /health, port: 5000}
          initialDelaySeconds: 5
          periodSeconds: 10
  volumeClaimTemplates:
  - metadata: {name: data}
    spec:
      accessModes: [ReadWriteOnce]
      resources:
        requests: {storage: 100Mi}

```

<a id="file-32"></a>

### solution/storage-experiments.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata: {name: ephemeral, namespace: lab-vlad-4}
spec:
  replicas: 1
  selector: {matchLabels: {app: ephemeral}}
  template:
    metadata: {labels: {app: ephemeral}}
    spec:
      containers:
      - name: calc
        image: calc-app:v4
        imagePullPolicy: Never
        ports: [{containerPort: 5000}]
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: emptydir, namespace: lab-vlad-4}
spec:
  replicas: 1
  selector: {matchLabels: {app: emptydir}}
  template:
    metadata: {labels: {app: emptydir}}
    spec:
      containers:
      - name: calc
        image: calc-app:v4
        imagePullPolicy: Never
        ports: [{containerPort: 5000}]
        volumeMounts: [{name: data, mountPath: /data}]
      volumes:
      - name: data
        emptyDir: {}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: hostpath, namespace: lab-vlad-4}
spec:
  replicas: 1
  selector: {matchLabels: {app: hostpath}}
  template:
    metadata: {labels: {app: hostpath}}
    spec:
      containers:
      - name: calc
        image: calc-app:v4
        imagePullPolicy: Never
        ports: [{containerPort: 5000}]
        volumeMounts: [{name: data, mountPath: /data}]
      volumes:
      - name: data
        hostPath: {path: /mnt/lab-vlad-block4, type: DirectoryOrCreate}

```

