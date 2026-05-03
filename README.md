# Déploiement K3s — Gestionnaire de Tâches

## Cluster
- Master : 192.168.215.10
- Worker1 : 192.168.215.11
- Worker2 : 192.168.215.12

## Déploiement

```bash
# Appliquer tous les manifests
kubectl apply -f manifests/namespace/
kubectl apply -f manifests/database/
kubectl apply -f manifests/backend/
kubectl apply -f manifests/frontend/
```

## Vérification

```bash
kubectl get all -n tasks-app
```