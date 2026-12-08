# Kubernetes RBAC – Role-Based Access Control

A complete hands-on practical demonstrating how to manage user permissions in Kubernetes using ServiceAccounts, Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings.

---

## 1. What is Kubernetes RBAC?

RBAC stands for **Role-Based Access Control**.

It is used to control who can perform which actions on Kubernetes resources.

Imagine you are working in a company where three employees are working on the same Kubernetes project.

**Company Project: DevOps Application**

| User | Designation | Access Level |
|---|---|---|
| User 1 | Senior DevOps Engineer | Admin Access |
| User 2 | Developer | Read-Only Access |
| User 3 | Fresher | Limited Access |

### User 1 – Senior DevOps Engineer

- Create Deployments
- Update Deployments
- Delete Deployments
- Create Services
- Manage application resources

### User 2 – Developer

- View Pods
- View Deployments
- View Services
- View ConfigMaps
- Cannot create or delete resources

### User 3 – Fresher

- View namespace information
- Cannot view application resources
- Cannot create or delete resources

**Question:** Can we give all three users the same permissions?

**Answer:** No! Each person has different responsibilities. That's why we use Kubernetes RBAC.

---

## 2. Components of Kubernetes RBAC

There are four conceptual components, represented by five Kubernetes resource kinds.

### 1. ServiceAccount

A ServiceAccount provides an identity to an application or process inside Kubernetes.

For this practical, we create three ServiceAccounts:

- admin
- developer
- fresher

### 2. Role

A Role defines what actions are allowed on resources inside one particular namespace.

**Example:** A developer can view Pods in namespace `ns1`, but cannot view Pods in `ns2` unless separately granted permission.

### 3. ClusterRole

A ClusterRole defines permissions that can apply to cluster-scoped resources or namespaced resources, depending on how it is bound.

Examples:

- View namespaces
- View nodes
- Define permissions for Pods and Deployments
- Reuse the same permission definition in multiple namespaces

### 4. RoleBinding

RoleBinding grants permissions within a particular namespace.

It can reference either a Role or a ClusterRole.

**Example:** Give a developer read-only access to namespace `ns1`.

### 5. ClusterRoleBinding

ClusterRoleBinding grants the permissions defined by a ClusterRole across the cluster.

**Example:** Allow a fresher to view all namespace objects.

### Simple Way to Remember

| Resource | Purpose |
|---|---|
| Role | Defines namespace-level permissions |
| ClusterRole | Defines reusable or cluster-level permissions |
| RoleBinding | Grants permissions in one namespace |
| ClusterRoleBinding | Grants permissions cluster-wide |

---

## 3. Practical Architecture

In this practical, we create three namespaces and three ServiceAccounts.

| ServiceAccount | Permissions | Namespace Scope |
|---|---|---|
| admin | Manage application resources | ns1, ns2, ns3 |
| developer | Read-only application access | ns1, ns2, ns3 |
| fresher | View namespace information only | Cluster-wide namespace objects |

### Architecture Flow

```text
                  KUBERNETES CLUSTER
                         |
          +--------------+--------------+
          |              |              |
         ns1            ns2            ns3
          |              |              |
     Admin Access   Admin Access   Admin Access
     Developer      Developer      Developer
     Read-Only      Read-Only      Read-Only

                         |
                  FRESHER ACCESS
                         |
                View Namespace Objects
                No Application Access
```

---

## 4. Project Structure

```text
KUBERNETES-RBAC/
│
├── serviceaccounts.yaml
│
├── admin-rolebinding.yaml
│
├── developer-rolebinding.yaml
│
├── fresher-rbac.yaml
│
└── deployment-service.yaml
```

---

# 5. Complete Hands-On Practical

## Step 1: Check Kubernetes Cluster

First, verify that your Kubernetes cluster is running.

```bash
kubectl get nodes
```

Check existing namespaces:

```bash
kubectl get namespaces
```

## Step 2: Create Multiple Namespaces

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

## Step 3: Create Three ServiceAccounts

Create three ServiceAccounts:

1. admin
2. developer
3. fresher

Apply the configuration:

```bash
kubectl apply -f serviceaccounts.yaml
```

Verify:

```bash
kubectl get sa -n default
```

## Step 4: Give Admin Permissions

**Requirement:** Admin should be able to manage application resources in all three namespaces.

We use the built-in Kubernetes `admin` ClusterRole and attach it using three RoleBindings.

Apply:

```bash
kubectl apply -f admin-rolebinding.yaml
```

Verify:

```bash
kubectl get rolebinding -A
```

**Result:** Admin receives namespace-scoped administrative permissions in `ns1`, `ns2`, and `ns3`.

Note: The built-in `admin` ClusterRole does not provide unrestricted cluster administrator access. It does not automatically grant access to cluster-scoped resources such as Nodes or Namespaces.

## Step 5: Give Developer Read-Only Permissions

**Requirement:** Developer should only view application resources in all three namespaces.

We use the built-in Kubernetes `view` ClusterRole.

Apply:

```bash
kubectl apply -f developer-rolebinding.yaml
```

Verify:

```bash
kubectl get rolebinding -A
```

**Result:** Developer can view permitted application resources in `ns1`, `ns2`, and `ns3`, but cannot create, update, or delete them.

Note: The built-in `view` ClusterRole does not allow reading Secrets.

## Step 6: Give Fresher Namespace-Only Permissions

**Requirement:** Fresher should only view namespace information.

We create a custom ClusterRole and ClusterRoleBinding.

Apply:

```bash
kubectl apply -f fresher-rbac.yaml
```

Verify:

```bash
kubectl get clusterrole namespace-viewer

kubectl get clusterrolebinding fresher-binding
```

**Result:** Fresher can view namespace objects across the cluster but cannot view application resources inside those namespaces.

## Step 7: Create Application Resources for Testing

Now deploy an Nginx application inside namespace `ns2`.

Apply:

```bash
kubectl apply -f deployment-service.yaml -n ns2
```

Verify all resources:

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

**Result:** We have an Nginx Deployment with two replicas and a ClusterIP Service.

Now we can test the permissions of all three ServiceAccounts.

---

# 6. Test RBAC Permissions

We use the following command to check whether a user can perform a particular action:

```bash
kubectl auth can-i
```

To test our ServiceAccounts, we use the `--as` option.

### ServiceAccount Impersonation Format

```bash
--as=system:serviceaccount:default:USERNAME
```

Replace `USERNAME` with:

- admin
- developer
- fresher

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

---

# 7. View Complete RBAC Permissions

### View Admin Permissions

```bash
kubectl auth can-i --list -n ns2 \
  --as=system:serviceaccount:default:admin
```

### View Developer Permissions

```bash
kubectl auth can-i --list -n ns2 \
  --as=system:serviceaccount:default:developer
```

### View Fresher Permissions

```bash
kubectl auth can-i --list \
  --as=system:serviceaccount:default:fresher
```

---

# 8. Important Kubernetes RBAC Commands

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

# 9. Final RBAC Permission Matrix

| Permission | Admin | Developer | Fresher |
|---|---|---|---|
| View Namespaces | No | No | Yes |
| View Pods | Yes | Yes | No |
| View Deployments | Yes | Yes | No |
| View Services | Yes | Yes | No |
| View ConfigMaps | Yes | Yes | No |
| Create Deployments | Yes | No | No |
| Update Deployments | Yes | No | No |
| Delete Deployments | Yes | No | No |
| Create Services | Yes | No | No |
| Delete Pods | Yes | No | No |

**Important:** This matrix describes the permissions configured in this practical. Admin and Developer have namespace-scoped permissions in the three project namespaces. Fresher can view namespace objects, not the resources inside them.

---

# 10. Troubleshooting

### Problem 1: Error – Forbidden: User cannot impersonate

When using `--as`, you may receive an error similar to:

```text
Error from server (Forbidden):
User cannot impersonate resource "serviceaccounts"
```

**Reason:** Your current Kubernetes identity does not have permission to impersonate the requested ServiceAccount.

**Solution:** Use a cluster administrator identity with the required impersonation permission, or authenticate separately using the ServiceAccount's token and a dedicated kubeconfig context.

Remember: `--as` is an impersonation feature. It does not log you in using the ServiceAccount's token.

### Problem 2: Namespace Already Exists

If you receive:

```text
Error from server (AlreadyExists)
```

It means the namespace already exists.

Check:

```bash
kubectl get namespaces
```

### Problem 3: Application Pods Are Not Running

Check:

```bash
kubectl get pods -n ns2

kubectl describe pod POD_NAME -n ns2

kubectl get events -n ns2
```

---

# 11. What We Learned

After completing this practical, we understand:

1. What Kubernetes RBAC is.
2. Why RBAC is required in real-world projects.
3. What a ServiceAccount is.
4. Difference between Role and ClusterRole.
5. Difference between RoleBinding and ClusterRoleBinding.
6. How to assign different permissions to different identities.
7. How to provide Admin access.
8. How to provide Read-Only access.
9. How to provide Namespace-Only access.
10. How to verify permissions using `kubectl auth can-i`.

---

## 12. Real-World Use Case

In a production Kubernetes environment, different team members require different permissions.

- **Senior DevOps Engineers:** Manage application resources.
- **Developers:** View and monitor application resources.
- **New Employees:** Receive limited access based on their responsibilities.

Kubernetes RBAC helps organizations implement the **Principle of Least Privilege**.

It means:

"Give every user only the permissions required to perform their job."

**End of Kubernetes RBAC Practical.**