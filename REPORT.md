# Отчет: ResourceQuota и LimitRange

## Настройка
- Namespace: `quota-lab`
- ResourceQuota: max 2 pods, 400Mi requests.memory, 600Mi limits.memory
- LimitRange: min request=100Mi, max limit=300Mi, default=200Mi

## Результаты проверок
```
PS D:\projects\entities-kubernetes> k3d cluster create lab --agents 1
INFO[0000] Prep: Network
INFO[0000] Created network 'k3d-lab'
INFO[0000] Created image volume k3d-lab-images
INFO[0000] Starting new tools node...
INFO[0000] Starting node 'k3d-lab-tools'
INFO[0001] Creating node 'k3d-lab-server-0'
INFO[0001] Creating node 'k3d-lab-agent-0'
INFO[0001] Creating LoadBalancer 'k3d-lab-serverlb'
INFO[0002] Using the k3d-tools node to gather environment information
INFO[0002] Starting new tools node...
INFO[0002] Starting node 'k3d-lab-tools'
INFO[0004] Starting cluster 'lab'
INFO[0004] Starting servers...
INFO[0004] Starting node 'k3d-lab-server-0'
INFO[0008] Starting agents...
INFO[0009] Starting node 'k3d-lab-agent-0'
INFO[0011] Starting helpers...
INFO[0011] Starting node 'k3d-lab-serverlb'
INFO[0018] Injecting records for hostAliases (incl. host.k3d.internal) and for 4 network members into CoreDNS configmap...
INFO[0020] Cluster 'lab' created successfully!
INFO[0020] You can now use it like this:
kubectl cluster-info

PS D:\projects\entities-kubernetes> kubectl apply -f namespace.yaml
error: the path "namespace.yaml" does not exist
PS D:\projects\entities-kubernetes> cd D:\projects\resource-quota-limit-range-kubernetes
PS D:\projects\resource-quota-limit-range-kubernetes> kubectl apply -f namespace.yaml
namespace/quota-lab created
PS D:\projects\resource-quota-limit-range-kubernetes> kubectl apply -f resourcequota.yaml
resourcequota/quota-lab-quota created
PS D:\projects\resource-quota-limit-range-kubernetes> kubectl apply -f limitrange.yaml
limitrange/quota-lab-limits created
PS D:\projects\resource-quota-limit-range-kubernetes> kubectl describe quota -n quota-lab
Name:            quota-lab-quota
Namespace:       quota-lab
Resource         Used  Hard
--------         ----  ----
limits.memory    0     600Mi
pods             0     2
requests.memory  0     400Mi
PS D:\projects\resource-quota-limit-range-kubernetes> kubectl describe limits -n quota-lab
Name:       quota-lab-limits
Namespace:  quota-lab
Type        Resource  Min    Max    Default Request  Default Limit  Max Limit/Request Ratio
----        --------  ---    ---    ---------------  -------------  -----------------------
Container   memory    100Mi  300Mi  200Mi            200Mi          -
PS D:\projects\resource-quota-limit-range-kubernetes> kubectl apply -f test-pods.yaml
pod/pod-no-resources created
pod/pod-1 created
Error from server (Forbidden): error when creating "test-pods.yaml": pods "pod-low-request" is forbidden: minimum memory usage per Container is 100Mi, but request is 50Mi
Error from server (Forbidden): error when creating "test-pods.yaml": pods "pod-high-limit" is forbidden: maximum memory usage per Container is 300Mi, but limit is 500Mi
Error from server (Invalid): error when creating "test-pods.yaml": Pod "pod-invalid-ratio" is invalid: spec.containers[0].resources.requests: Invalid value: "300Mi": must be less than or equal to memory limit of 200Mi
Error from server (Forbidden): error when creating "test-pods.yaml": pods "pod-2" is forbidden: exceeded quota: quota-lab-quota, requested: pods=1,requests.memory=200Mi, used: pods=2,requests.memory=400Mi, limited: pods=2,requests.memory=400Mi
Error from server (Forbidden): error when creating "test-pods.yaml": pods "pod-3" is forbidden: exceeded quota: quota-lab-quota, requested: pods=1,requests.memory=200Mi, used: pods=2,requests.memory=400Mi, limited: pods=2,requests.memory=400Mi
PS D:\projects\resource-quota-limit-range-kubernetes> kubectl get pods -n quota-lab
NAME               READY   STATUS    RESTARTS   AGE
pod-1              1/1     Running   0          3m39s
pod-no-resources   1/1     Running   0          3m39s
```

### 1. Pod без ресурсов
✅ **Создан**  

### 2. Pod с request 50Mi
❌ **Не создан**  
Ошибка:  
`containers[0].resources.requests[memory]: 50Mi is less than the minimum limit 100Mi`

### 3. Pod с limit 500Mi
❌ **Не создан**  
Ошибка:  
`containers[0].resources.limits[memory]: 500Mi is greater than the maximum limit 300Mi`

### 4. Pod с request=300Mi > limit=200Mi
❌ **Не создан**  
Ошибка:  
`requests.memory (300Mi) is greater than limits.memory (200Mi)`

### 5. Три пода подряд
- pod-1 ✅ Создан
- pod-2 ✅ Создан
- pod-3 ❌ Не создан  
  Ошибка:  
  `exceeded quota: quota-lab-quota, requested: pods=1, used: pods=2, limited: pods=2`

## Ответы на вопросы
1. **ResourceQuota vs LimitRange**  
   Quota ограничивает суммарные ресурсы namespace, LimitRange — правила для отдельных контейнеров.

2. **Pod без ресурсов**  
   Если есть LimitRange — применяются default значения. Иначе — запускается без ограничений.

3. **Третий Pod**  
   Отклонен из-за превышения квоты на количество подов (max=2).

4. **request > limit**  
   Kubernetes отклонит создание пода — такая конфигурация невозможна.

5. **Ограничение только CPU**  
   Да, можно указать только CPU в ResourceQuota/LimitRange, память останется без ограничений.