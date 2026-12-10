
# INSTALL HELM AND NGINX INGRESS CONTROLLER

There are two methods to install the NGINX Ingress Controller:

1. Using Helm
2. Using Kubernetes YAML Manifest

---

# METHOD 1: INSTALL NGINX INGRESS USING HELM

## Step 1: Install Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify Helm installation:

```bash
helm version
```

## Step 2: Add NGINX Ingress Helm Repository

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
```

Update Helm repository:

```bash
helm repo update
```

## Step 3: Create Namespace

```bash
kubectl create namespace ingress-nginx
```

## Step 4: Install NGINX Ingress Controller

```bash
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --set controller.service.type=LoadBalancer \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/aws-load-balancer-type"="nlb" \
  --set controller.replicaCount=2
```

### Explanation

- `controller.service.type=LoadBalancer` - Creates an external LoadBalancer service.
- `aws-load-balancer-type=nlb` - Creates an AWS Network Load Balancer (NLB).
- `controller.replicaCount=2` - Creates two Ingress Controller replicas.

## Step 5: Verify Installation

Check pods:

```bash
kubectl get pods -n ingress-nginx
```

Check services:

```bash
kubectl get svc -n ingress-nginx
```

Check all resources:

```bash
kubectl get all -n ingress-nginx
```

---

# METHOD 2: INSTALL NGINX INGRESS USING YAML MANIFEST

## Step 1: Apply NGINX Ingress Controller Manifest

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/aws/deploy.yaml
```

This command downloads and applies the AWS-specific NGINX Ingress Controller Kubernetes manifest.

## Step 2: Verify Installation

Check pods:

```bash
kubectl get pods -n ingress-nginx
```

Check services:

```bash
kubectl get svc -n ingress-nginx
```

Check all resources:

```bash
kubectl get all -n ingress-nginx
```

---

# IMPORTANT DIFFERENCE BETWEEN BOTH METHODS

| Feature | Helm Method | YAML Method |
|---|---|---|
| Installation | Helm command | kubectl apply |
| Configuration | Easy to customize | Edit YAML manifest |
| Replicas | Easily configurable | Depends on manifest |
| AWS NLB | Configured using Helm values | Depends on manifest |
| Management | Helm upgrade/uninstall | kubectl apply/delete |

### IMPORTANT NOTE

- Use only ONE installation method in the same cluster.
- Do not install both methods in the same namespace because they can create duplicate controllers and conflicting resources.
- Helm allows easy configuration and management of the Ingress Controller.
- The YAML method installs the controller using Kubernetes manifests.

---

# USEFUL VERIFICATION COMMANDS

```bash
kubectl get pods -n ingress-nginx

kubectl get svc -n ingress-nginx

kubectl get ingressclass

kubectl get all -n ingress-nginx

helm list -n ingress-nginx
```
