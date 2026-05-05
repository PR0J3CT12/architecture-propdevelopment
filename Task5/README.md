# Task 5 — Сетевые политики Kubernetes

## Что разворачивается

4 пода с метками и сервисами:

```
kubectl run front-end-app          --image=nginx --labels role=front-end          --expose --port 80
kubectl run back-end-api-app       --image=nginx --labels role=back-end-api       --expose --port 80
kubectl run admin-front-end-app    --image=nginx --labels role=admin-front-end    --expose --port 80
kubectl run admin-back-end-api-app --image=nginx --labels role=admin-back-end-api --expose --port 80
```

## Применение политик

```
kubectl apply -f non-admin-api-allow.yaml
```

## Что делают политики

| Политика | Назначение |
|----------|-----------|
| `default-deny-all` | Запрещает весь ingress и egress для всех подов — zero-trust baseline |
| `allow-dns-egress` | Разрешает исходящий DNS (UDP/TCP 53) всем подам для резолвинга имён |
| `front-end-to-back-end-api` | Разрешает ingress в `back-end-api` от `front-end` на порт 80 |
| `front-end-egress-to-back-end-api` | Разрешает egress из `front-end` в `back-end-api` на порт 80 |
| `back-end-api-egress-to-front-end` | Разрешает egress из `back-end-api` в `front-end` на порт 80 |
| `admin-front-end-to-admin-back-end-api` | Разрешает ingress в `admin-back-end-api` от `admin-front-end` на порт 80 |
| `admin-front-end-egress-to-admin-back-end-api` | Разрешает egress из `admin-front-end` в `admin-back-end-api` на порт 80 |
| `admin-back-end-api-egress-to-admin-front-end` | Разрешает egress из `admin-back-end-api` в `admin-front-end` на порт 80 |

## Схема трафика

```
front-end  <-->  back-end-api          (разрешено)
admin-front-end  <-->  admin-back-end-api  (разрешено)

front-end  -->  admin-*                (запрещено)
admin-front-end  -->  back-end-api    (запрещено)
```
