# Kubernetes Labs

Hands-on Kubernetes and DevOps practice.

## Lab 2 - ConfigMaps, Secrets, Environment Variables and Persistent Storage

### Tasks

1. Check how many ConfigMaps exist in the environment.
2. Create ConfigMap `webapp-config-map` with `APP_COLOR=darkblue`.
3. Create Pod `webapp-color` using nginx and the ConfigMap.
4. Check how many Secrets exist in the system.
5. Check how many secrets are defined in `default-token`.
6. Create Pod `db-pod` using image `mysql:5`.
7. Check the Pod status and explain why it is not ready.
8. Create Secret `db-secret` with:
   - MYSQL_DATABASE=sql01
   - MYSQL_USER=user1
   - MYSQL_PASSWORD=password
   - MYSQL_ROOT_PASSWORD=password123
9. Configure `db-pod` to load environment variables from `db-secret`.
10. Create multi-container Pod `yellow` with:
    - lemon: busybox
    - gold: redis
11. Create Pod `red` using redis with a busybox initContainer that sleeps for 20 seconds.
12. Create Pod `print-envars-greeting` using bash, with the required environment variables and echo command.
13. Find the default kubeconfig file location.
14. Count the clusters in the default kubeconfig.
15. Identify the user configured in the current context.
16. Create PersistentVolume `pv-log`:
    - Storage: 100Mi
    - Access Mode: ReadWriteMany
    - Host Path: /pv/log
17. Create PersistentVolumeClaim `claim-log-1`:
    - Storage Request: 50Mi
    - Access Mode: ReadWriteMany
18. Create Pod `webapp` using nginx and PVC `claim-log-1`, mounted at `/var/log/nginx`.

## Technologies

- Kubernetes
- kubectl
- YAML
- Docker
