# Kubernetes RBAC – Complete Hands-on Practical

## Project Overview

RBAC stands for Role-Based Access Control.

Kubernetes RBAC is used to control who can perform which actions on Kubernetes resources.

In this practical, we create three different users using Kubernetes ServiceAccounts and assign different permissions to each user.

### Project Scenario

Imagine a company with three employees working on the same Kubernetes project.

| User | Role | Permissions |
|---|---|---|
| Admin | Senior DevOps Engineer | Create, view, update and delete application resources |
| Developer | Developer | Read-only access to application resources |
| Fresher | New Employee | View namespace information only |

## Project Structure

```text
KUBERNETES-RBAC/
│
├── serviceaccounts.yaml
├── admin-rolebinding.yaml
├── developer-rolebinding.yaml
├── fresher-rbac.yaml
└── deployment-service.yaml
```

---

# Step 1: Check Kubernetes Cluster

First, verify that your Kubernetes cluster is running.

```bash
kubectl get nodes
```

Check existing namespaces:

```bash
kubectl get namespaces
```

# Step 2: Create Multiple Namespaces

Create three namespaces for our company project.

```bash
kubectl create namespace ns1
kubectl create namespace ns2
kubectl create namespace ns3
```

Verify:

```bash
kubectl get namespaces
```

**Explanation:**

We created three separate environments inside our Kubernetes cluster.

# Step 3: Create Three ServiceAccounts

We will create three ServiceAccounts:

1. admin
2. developer
3. fresher

Apply the ServiceAccount configuration:

```bash
kubectl apply -f serviceaccounts.yaml
```

Verify:

```bash
kubectl get sa -n default
```

**Explanation:**

ServiceAccount provides an identity to an application or process inside Kubernetes.

For this practical, each employee has a separate ServiceAccount identity.

# Step 4: Give Admin Permissions

Our requirement:

Admin should be able to manage application resources in all three namespaces.

We use the built-in Kubernetes `admin` ClusterRole and attach it using RoleBindings.

Apply:

```bash
kubectl apply -f admin-rolebinding.yaml
```

Verify:

```bash
kubectl get rolebinding -A
```

**Explanation:**

We attached the admin ClusterRole to the admin ServiceAccount using three RoleBindings.

Admin can manage permitted application resources in:

- ns1
- ns2
- ns3

Note: The built-in admin ClusterRole provides namespace-level administrative permissions, not unrestricted cluster administrator access.

# Step 5: Give Developer Read-Only Permissions

Our requirement:

Developer should only view application resources.

Permissions include:

- View Pods
- View Deployments
- View Services
- View ConfigMaps
- Cannot create resources
- Cannot update resources
- Cannot delete resources

Apply:

```bash
kubectl apply -f developer-rolebinding.yaml
```

Verify:

```bash
kubectl get rolebinding -A
```

**Explanation:**

We attached the built-in `view` ClusterRole to the developer ServiceAccount using RoleBindings in all three namespaces.

Developer can view application resources in ns1, ns2 and ns3 but cannot modify them.

Note: The built-in view ClusterRole intentionally does not provide access to Secrets.

# Step 6: Give Fresher Namespace-Only Permissions

Our requirement:

Fresher should only view namespace information.

Fresher should not view:

- Pods
- Deployments
- Services
- ConfigMaps

Apply:

```bash
kubectl apply -f fresher-rbac.yaml
```

Verify:

```bash
kubectl get clusterrole namespace-viewer

kubectl get clusterrolebinding fresher-binding
```

**Explanation:**

We created a custom ClusterRole and ClusterRoleBinding.

Fresher can view namespaces across the Kubernetes cluster but cannot access application resources inside those namespaces.

# Step 7: Create Application Resources for Testing

Now we need an application to test the permissions of our three identities.

We will deploy an Nginx application inside namespace ns2.

Apply:

```bash
kubectl apply -f deployment-service.yaml -n ns2
```

Verify:

```bash
kubectl get all -n ns2
```

Check Pods:

```bash
kubectl get pods -n ns2
```

Check Deployments:

```bash
kubectl get deployments -n ns2
```

Check Services:

```bash
kubectl get services -n ns2
```

**Explanation:**

We deployed an Nginx application with two replicas and created a ClusterIP Service.

Now we can test whether Admin, Developer and Fresher have the correct permissions.

# Step 8: Test RBAC Permissions

We will use the following command:

```bash
kubectl auth can-i
```

This command checks whether a particular identity is allowed to perform an action on a Kubernetes resource.

We