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

We will use the `--as` option to impersonate each ServiceAccount.

The impersonation format is:

```bash
--as=system:serviceaccount:default:USERNAME
```

Important: Your current Kubernetes identity must have permission to impersonate ServiceAccounts.

## A. Test Admin Permissions

### 1. Check whether Admin can view Pods

```bash
kubectl auth can-i get pods -n ns2 \
  --as=system:serviceaccount:default:admin
```

Expected output:

```text
yes
```

### 2. Check whether Admin can delete Deployments

```bash
kubectl auth can-i delete deployments -n ns2 \
  --as=system:serviceaccount:default:admin
```

Expected output:

```text
yes
```

### 3. Check whether Admin can create Services

```bash
kubectl auth can-i create services -n ns2 \
  --as=system:serviceaccount:default:admin
```

Expected output:

```text
yes
```

## B. Test Developer Permissions

### 1. Check whether Developer can view Pods

```bash
kubectl auth can-i get pods -n ns2 \
  --as=system:serviceaccount:default:developer
```

Expected output:

```text
yes
```

### 2. Check whether Developer can view Deployments

```bash
kubectl auth can-i get deployments -n ns2 \
  --as=system:serviceaccount:default:developer
```

Expected output:

```text
yes
```

### 3. Check whether Developer can create Deployments

```bash
kubectl auth can-i create deployments -n ns2 \
  --as=system:serviceaccount:default:developer
```

Expected output:

```text
no
```

### 4. Check whether Developer can delete Pods

```bash
kubectl auth can-i delete pods -n ns2 \
  --as=system:serviceaccount:default:developer
```

Expected output:

```text
no
```

## C. Test Fresher Permissions

### 1. Check whether Fresher can view Namespaces

```bash
kubectl auth can-i list namespaces \
  --as=system:serviceaccount:default:fresher
```

Expected output:

```text
yes
```

### 2. Check whether Fresher can view Pods

```bash
kubectl auth can-i get pods -n ns2 \
  --as=system:serviceaccount:default:fresher
```

Expected output:

```text
no
```

### 3. Check whether Fresher can create Deployments

```bash
kubectl auth can-i create deployments -n ns2 \
  --as=system:serviceaccount:default:fresher
```

Expected output:

```text
no
```

# Step 9: View Complete RBAC Permissions

Check permissions available to Admin:

```bash
kubectl auth can-i --list -n ns2 \
  --as=system:serviceaccount:default:admin
```

Check permissions available to Developer:

```bash
kubectl auth can-i --list -n ns2 \
  --as=system:serviceaccount:default:developer
```

Check permissions available to Fresher:

```bash
kubectl auth can-i --list \
  --as=system:serviceaccount:default:fresher
```

# Step 10: Important Kubernetes RBAC Commands

### ServiceAccounts

```bash
kubectl get sa -A
```

### Roles

```bash
kubectl get role -A
```

### ClusterRoles

```bash
kubectl get clusterrole
```

### RoleBindings

```bash
kubectl get rolebinding -A
```

### ClusterRoleBindings

```bash
kubectl get clusterrolebinding
```

### View Application Resources

```bash
kubectl get all -n ns2
```

### Describe Admin RoleBinding

```bash
kubectl describe rolebinding admin-binding -n ns1
```

### View Developer Permissions

```bash
kubectl auth can-i --list -n ns2 \
  --as=system:serviceaccount:default:developer
```

---

# Final RBAC Permission Matrix

| Permission | Admin | Developer | Fresher |
|---|---|---|---|
| View Namespaces | No | No | Yes |
| View Pods | Yes | Yes | No |
| View Deployments | Yes | Yes | No |
| View Services | Yes | Yes | No |
| Create Deployments | Yes | No | No |
| Update Deployments | Yes | No | No |
| Delete Deployments | Yes | No | No |
| Create Services | Yes | No | No |
| Delete Pods | Yes | No | No |

*Permissions in this table refer to the namespace-scoped project permissions and the namespace-viewing permission explicitly configured in this practical.*

# What We Learned

1. What is Kubernetes RBAC?
2. What is a ServiceAccount?
3. Difference between Role and ClusterRole.
4. Difference between RoleBinding and ClusterRoleBinding.
5. How to assign permissions to different identities.
6. How to provide read-only permissions.
7. How to provide namespace-only permissions.
8. How to test Kubernetes permissions using `kubectl auth can-i`.
9. How to use ServiceAccount impersonation with `--as`.

## Real-World Use Case

In a production Kubernetes environment, different team members require different permissions.

- Senior DevOps Engineers manage application resources.
- Developers monitor and view application resources.
- New employees receive limited access.

Kubernetes RBAC helps organizations implement the principle of **Least Privilege**, which means giving each identity only the permissions it needs to perform its job.

**End of Kubernetes RBAC Practical.**