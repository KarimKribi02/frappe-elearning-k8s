\# Projet 4 : Plateforme E-Learning (Frappe LMS) \& Kubernetes (Minikube)



Architecture hybride combinant \*\*Frappe Learning (Docker Compose)\*\* pour la couche applicative et \*\*Kubernetes / Minikube\*\* pour l'orchestration, la haute disponibilité et l'auto-scaling.



\## Structure du projet

\- `docker-compose.yml` : Déploiement local Frappe LMS (MariaDB 10.8, Redis, Frappe).

\- `init.sh` : Script d'initialisation automatique du bench.

\- `k8s/` : Manifests Kubernetes (namespace `elearning`, Secrets, NetworkPolicy, MariaDB + PVC, Redis, Mosquitto MQTT, Deployment `elearning-app`, HPA).



\## 1. Lancer Frappe LMS (Docker Compose)

```bash

docker compose up -d

