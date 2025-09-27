# Vault + Kubernetes + External Secrets Operator (ESO) Demo

This project demonstrates how to integrate **HashiCorp Vault** with **Kubernetes** using the **External Secrets Operator (ESO)**.  
We will create secrets in Vault, sync them into Kubernetes, and inject them into Pods.

📺 Video Reference: [YouTube Tutorial](https://www.youtube.com/watch?v=CF6ARIXdA4A&feature=youtu.be)  
📂 Repo Inspiration: [rslim087a/vault-kubernetes-external-secrets-tutorial](https://github.com/rslim087a/vault-kubernetes-external-secrets-tutorial/tree/main)

---

## 1. Run Vault Locally (Docker)

Start a Vault container locally using `docker-compose.yml`:

```yaml
services:
  vault:
    image: hashicorp/vault:1.19.0
    container_name: vault
    ports:
      - "8200:8200"
    environment:
      - VAULT_DEV_ROOT_TOKEN_ID=root
      - VAULT_DEV_LISTEN_ADDRESS=0.0.0.0:8200
    cap_add:
      - IPC_LOCK
    command: server -dev
```

---

## 2. Configure Vault

1. Login to Vault:

   ```bash
   export VAULT_ADDR='http://127.0.0.1:8200'
   export VAULT_TOKEN='root'
   vault login $VAULT_TOKEN
   ```

2. Enable KV secrets engine:

   ```bash
   vault secrets enable -path=kv/org kv-v2
   ```

3. Add secrets:

   ```bash
   vault kv put kv/org/dev api-key=123
   vault kv put kv/org/prod api-key=this_is_prod
   vault kv put kv/org/stage APP_COLOR=blue
   ```

   > You can change values later (e.g., `APP_COLOR=red`) and watch pods pick them up.

---

## 3. Install External Secrets Operator (ESO)

Run the following in your Kubernetes cluster:

```bash
# Add the External Secrets Helm repository
helm repo add external-secrets https://charts.external-secrets.io

# Update Helm repositories
helm repo update

# Install External Secrets Operator
helm install external-secrets external-secrets/external-secrets   --namespace external-secrets   --create-namespace   --version 0.15.0
```

---

## 4. Create Authentication for Vault

```bash
# Create a namespace for our demo
kubectl create namespace demo

# Create a Kubernetes secret with the Vault token
kubectl create secret generic vault-token   --namespace demo   --from-literal=token=root
```

---

## 5. Create ClusterSecretStore

`clustersecretstore.yaml`:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "http://10.0.0.1:8200"
      path: "kv/org"
      version: "v2"
      auth:
        tokenSecretRef:
          name: vault-token
          key: token
          namespace: demo
```

Apply:

```bash
kubectl apply -f clustersecretstore.yaml
```

---

## 6. Create ExternalSecrets

### Dev API Key

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: dev-api-credentials
  namespace: demo
spec:
  refreshInterval: 1m
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: dev-api-credentials
  data:
  - secretKey: api-key
    remoteRef:
      key: dev
      property: api-key
```

### Prod API Key

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: prod-api-credentials
  namespace: demo
spec:
  refreshInterval: 1m
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: prod-api-credentials
  data:
  - secretKey: api-key
    remoteRef:
      key: prod
      property: api-key
```

### Stage App Color

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: stage-pod-color
  namespace: demo
spec:
  refreshInterval: 1m
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: stage-pod-color
  data:
  - secretKey: APP_COLOR
    remoteRef:
      key: stage
      property: APP_COLOR
```

Apply them:

```bash
kubectl apply -f dev-externalsecret.yaml
kubectl apply -f prod-externalsecret.yaml
kubectl apply -f stage-externalsecret.yaml
```

---

## 7. Test with Pods

### Example 1: Using `APP_COLOR` from Vault

`webapp-color.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-color
  namespace: demo
spec:
  containers:
  - name: webapp-color
    image: kodekloud/webapp-color:v2
    ports:
    - containerPort: 8080
    env:
    - name: APP_COLOR
      valueFrom:
        secretKeyRef:
          name: stage-pod-color
          key: APP_COLOR
```

Run the pod:

```bash
kubectl apply -f webapp-color.yaml
```

➡️ Open the pod in the browser. The color will update when you change the Vault secret `APP_COLOR`.

---

### Example 2: Using `api-key` from Vault

`api-consumer.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-consumer
  namespace: demo
spec:
  containers:
  - name: api-consumer
    image: busybox
    command: ['sh', '-c', 'echo "Using API Key: $API_KEY" && sleep 3600']
    env:
    - name: API_KEY
      valueFrom:
        secretKeyRef:
          name: dev-api-credentials
          key: api-key
```

Run the pod:

```bash
kubectl apply -f api-consumer.yaml
```

Check logs:

```bash
kubectl logs api-consumer -n demo
```

You should see:

```
Using API Key: 123
```

---

## 8. Verify

- Change the value of secrets in Vault (`APP_COLOR`, `api-key`).  
- ESO automatically reconciles and updates Kubernetes secrets.  
- Pods consuming these secrets will reflect the updates (if they read values dynamically or are restarted).

---

## 🎯 Summary

- Vault stores your secrets (`dev`, `prod`, `stage`).  
- ESO syncs secrets from Vault into Kubernetes secrets.  
- Pods consume these secrets directly as environment variables.  
- Updating Vault → ESO updates Kubernetes → Pods reflect new values.
