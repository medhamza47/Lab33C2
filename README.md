# TP 33 · Spring Boot sur Minikube

Construire l’image `docker build -t demo-k8s:1.0.0 .`, puis la charger
dans Minikube avec `minikube image load demo-k8s:1.0.0`.

Appliquer `k8s-namespace.yaml` en premier, puis `k8s-configmap.yaml`,
`k8s-deployment.yaml` et `k8s-service.yaml` avec `kubectl apply -f`.
Le Deployment lance deux réplicas. Sur Windows avec le pilote Docker,
`minikube service demo-k8s-service -n lab-k8s --url` donne l’URL du
service. Ajouter `/api/hello` à cette URL.
