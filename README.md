# Traefik with Neginx on Kind Cluster

## Step 1: Create KIND Cluster with Port Mappings

Create a KIND cluster configuration that maps ports 80 and 443 to your host machine. This is crucial for accessing services from your browser.

Use a file named `kind-config.yaml`

Create the cluster:

```bash
kind create cluster --config kind-config.yaml
```

Verify the cluster is running:

```bash
kubectl cluster-info --context kind-traefik-cluster
kubectl get nodes
```

## Step 2: Install Traefik Using Helm

Add the Traefik Helm repository:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
```

Use a custom values file `traefik-values.yaml` for KIND:

Install Traefik:

```bash
kubectl create namespace traefik

helm install traefik traefik/traefik \
  --namespace traefik \
  --set deployment.kind=DaemonSet \
  --set ports.web.hostPort=80 \
  --set ports.websecure.hostPort=443 \
  --set ingressRoute.dashboard.enabled=true
```

Verify Traefik is running:

```bash
kubectl get all -n traefik
```

## Step 3: Deploy Nginx Application

Use file named `nginx-deployment.yaml`:

Apply the deployment:

```bash
kubectl apply -f nginx-deployment.yaml
```

Verify the deployment:

```bash
kubectl get all -n demo
```

## Step 4: Create Ingress Resource

Use a file named `nginx-ingress.yaml`:

Apply the ingress:

```bash
kubectl apply -f nginx-ingress.yaml
```

Verify the ingress:

```bash
kubectl get ingress -n demo
kubectl describe ingress nginx-ingress -n demo
```
## Step 5: Configure Local DNS

Add an entry to your `/etc/hosts` file (or `C:\Windows\System32\drivers\etc\hosts` on Windows):

```
127.0.0.1 nginx.local
```

On Linux/Mac:
```bash
sudo echo "127.0.0.1 nginx.local" >> /etc/hosts
```

You should see the custom Nginx welcome page!

## Step 7: Access Traefik Dashboard

To access the Traefik dashboard, use port-forward:

```bash
kubectl port-forward -n traefik $(kubectl get pods -n traefik -l app.kubernetes.io/name=traefik -o name) 9000:9000
```

Then open your browser to:

```
http://localhost:9000/dashboard/
```