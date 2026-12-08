# KUBERNETES RBAC – ROLE-BASED ACCESS CONTROL

A complete hands-on Kubernetes RBAC practical using **KillerCoda**.

This project demonstrates how to create three identities, assign different permissions, authenticate with ServiceAccount tokens, and switch between users using separate `kubectl` contexts.

---

# TABLE OF CONTENTS

1. Project Scenario
2. RBAC Components
3. Practical Architecture
4. Project Structure
5. Practical 1 – Kubernetes RBAC Setup
6. Practical 2 – Actual User Login and Switching
7. Expected Results
8. Useful RBAC Commands
9. Troubleshooting and Important Notes
10. What We Learned

---

# 1. PROJECT SCENARIO

RBAC is used to control **who can perform which actions on Kubernetes resources**.

Imagine a company where three employees work on the same Kubernetes project: **DevOps Application**.

| Identity | Designation | Required Access |
|---|---|---|
| admin | Senior DevOps Engineer | Manage application resources |
| developer | Developer | Read-only access to application resources |
| fresher | New Employee | View namespace information only |

### User 1 – Admin

- View application resources.
- Create Deployments and Services.
- Update and delete application resources.

### User 2 – Developer

- View Pods.
- View Deployments.
- View Services.
- View ConfigMaps.
- Cannot create, update, or delete application resources.

### User 3 – Fresher

- View namespace information.
- Cannot view application resources.
- Cannot create, update, or delete application resources.

**Question:** Can we give all three identities the same permissions?

**Answer:** No. Each person has different responsibilities. Kubernetes RBAC allows us to assign permissions according to those responsibilities.

> Note: This practical uses Kubernetes ServiceAccounts as the three identities. In production, human users commonly authenticate through an identity provider.

---

# 2. RBAC COMPONENTS

The practical uses four conceptual components and five Kubernetes resource kinds.

### 1. ServiceAccount

A ServiceAccount provides an identity to a process or workload inside Kubernetes.

We create three ServiceAccounts:

- admin
- developer
- fresher

### 2. Role

A Role defines permissions on resources within one namespace.

Example: A Role can allow a developer to view Pods in ns1. That permission does not automatically apply to ns2.

### 3. ClusterRole

A ClusterRole defines permissions that can apply to cluster-scoped resources or namespaced resources, depending on how it is bound.

Examples include permissions for:

- Namespaces
- Nodes
- Pods and Deployments
- Reusable permission definitions across namespaces

### 4. RoleBinding

A RoleBinding grants permissions in one namespace. It can refer to either a Role or a ClusterRole.

Example: Bind a read-only ClusterRole to a developer in ns1.

### 5. ClusterRoleBinding

A ClusterRoleBinding grants the permissions in a ClusterRole at cluster scope.

Example: Allow the fresher identity to list namespace objects across the cluster.

### Quick Reference

| Resource | Purpose |
|---|---|
| Role | Defines permissions within a namespace |
| ClusterRole | Defines reusable or cluster-scoped permissions |
| RoleBinding | Grants permissions in one namespace |
| ClusterRoleBinding | Grants permissions at cluster scope |

---

# 3. PRACTICAL ARCHITECTURE

We create three namespaces and three ServiceAccounts.

| ServiceAccount | Permission Setup | Scope |
|---|---|---|
| admin | Built-in admin ClusterRole through RoleBindings | ns1, ns2, ns3 |
| developer | Built-in view ClusterRole through RoleBindings | ns1, ns2, ns3 |
| fresher | Custom namespace-viewer ClusterRole through ClusterRoleBinding | Namespace objects cluster-wide |

```text
                    KUBERNETES CLUSTER
                           |
             +-------------+-------------+
             |             |             |
            ns1           ns2           ns3
             |             |             |
           Admin         Admin         Admin
         Developer     Developer     Developer
         Read-only     Read-only     Read-only

                           |
                         Fresher
                           |
                 View namespace objects
                 No application access
```

---

# 4. PROJECT STRUCTURE

Create the following files:

```text
KUBERNETES-RBAC/
│
├── serviceaccounts.yaml
├── admin-rolebinding.yaml
├── developer-rolebinding.yaml
├── fresher-rbac.yaml
└── deployment-service.yaml
```

The YAML manifests are maintained separately and are intentionally not duplicated in this README.

---

# 5. PRACTICAL 1 – KUBERNETES RBAC SETUP

**Objective:** Configure Kubernetes RBAC and assign different permissions to Admin, Developer, and Fresher.

Run these steps in the original KillerCoda administrator terminal.

## Step 1: Check the Kubernetes cluster

```bash
kubectl get nodes
kubectl get namespaces
```

Make sure the cluster is running and accessible.

## Step 2: Create three namespaces

```bash
kubectl create namespace ns1
kubectl create namespace ns2
kubectl create namespace ns3
```

Verify:

```bash
kubectl get namespaces
```

## Step 3: Create three ServiceAccounts

Apply the ServiceAccount manifest:

```bash
kubectl apply -f serviceaccounts.yaml
```

Verify:

```bash
kubectl get sa -n default
```

You should see:

- admin
- developer
- fresher

## Step 4: Give Admin permissions

The Admin ServiceAccount receives the built-in admin ClusterRole through a separate RoleBinding in each project namespace.

Apply:

```bash
kubectl apply -f admin-rolebinding.yaml
```

Verify:

```bash
kubectl get rolebinding -A
```

**Result:** Admin receives namespace-scoped administrative permissions in ns1, ns2, and ns3.

The built-in admin ClusterRole is not the same as cluster-admin. It does not grant unrestricted access to cluster-scoped resources such as Nodes or Namespaces.

## Step 5: Give Developer read-only permissions

The Developer ServiceAccount receives the built-in view ClusterRole through a RoleBinding in each project namespace.

Apply:

```bash
kubectl apply -f developer-rolebinding.yaml
```

Verify:

```bash
kubectl get rolebinding -A
```

**Result:** Developer can view permitted application resources in ns1, ns2, and ns3, but cannot create, update, or delete those resources.

The built-in view ClusterRole does not grant permission to read Secrets.

## Step 6: Give Fresher namespace-only permissions

The Fresher ServiceAccount receives a custom ClusterRole that permits viewing namespace objects. A ClusterRoleBinding grants that permission at cluster scope.

Apply:

```bash
kubectl apply -f fresher-rbac.yaml
```

Verify:

```bash
kubectl get clusterrole namespace-viewer
kubectl get clusterrolebinding fresher-binding
```

**Result:** Fresher can list and view namespace objects, but cannot view Pods, Deployments, or Services inside those namespaces.

## Step 7: Deploy an application for testing

Deploy Nginx in ns2:

```bash
kubectl apply -f deployment-service.yaml -n ns2
```

Verify:

```bash
kubectl get all -n ns2
kubectl get pods -n ns2
kubectl get deployments -n ns2
kubectl get services -n ns2
```

The practical now has an Nginx Deployment with two replicas and a ClusterIP Service in ns2.

## Step 8: Verify RBAC permissions

Before creating separate login contexts, verify that the permissions have been assigned correctly.

These commands use Kubernetes impersonation with `--as`; they do not create a separate login.

Your current administrator identity must have permission to impersonate the ServiceAccounts. If impersonation is not permitted, continue to Practical 2 and test using the actual ServiceAccount tokens.

### Admin checks

```bash
kubectl auth can-i get pods -n ns2 \
  --as=system:serviceaccount:default:admin

kubectl auth can-i create deployments -n ns2 \
  --as=system:serviceaccount:default:admin

kubectl auth can-i delete services -n ns2 \
  --as=system:serviceaccount:default:admin
```

Expected: `yes` for these namespace-scoped application actions.

### Developer checks

```bash
kubectl auth can-i get pods -n ns2 \
  --as=system:serviceaccount:default:developer

kubectl auth can-i get deployments -n ns2 \
  --as=system:serviceaccount:default:developer

kubectl auth can-i create deployments -n ns2 \
  --as=system:serviceaccount:default:developer
```

Expected:

```text
yes
yes
no
```

### Fresher checks

```bash
kubectl auth can-i list namespaces \
  --as=system:serviceaccount:default:fresher

kubectl auth can-i get pods -n ns2 \
  --as=system:serviceaccount:default:fresher
```

Expected:

```text
yes
no
```

## Practical 1 Completed

At this point:

- Three namespaces are created.
- Three ServiceAccounts are created.
- Admin permissions are configured.
- Developer read-only permissions are configured.
- Fresher namespace-only permissions are configured.
- The Nginx application is deployed.
- RBAC permissions are verified.

**Now we will move to Practical 2.**

In Practical 1, we configured permissions. In Practical 2, we will use those permissions to authenticate as Admin, Developer, and Fresher and switch between their identities.

---

# 6. PRACTICAL 2 – KUBERNETES RBAC: ACTUAL USER LOGIN AND SWITCHING

**Objective:** Create separate kubeconfig users, authenticate using ServiceAccount tokens, and switch between Admin, Developer, and Fresher.

## Part A – Create Separate User Logins

In this section, we create a separate kubeconfig user and context for each ServiceAccount.

A **ServiceAccount token** authenticates the identity.

A **kubeconfig context** selects the cluster, identity, and default namespace used by kubectl.

> Run all commands in this section in the same terminal session, using the original administrator context. The shell variables created below are needed by later commands.

## Step 1: Get the existing cluster name

Check the current context:

```bash
kubectl config current-context
```

Get the cluster name associated with the current context:

```bash
CLUSTER=$(kubectl config view --minify -o jsonpath='{.contexts[0].context.cluster}')
```

Check the variable:

```bash
echo "$CLUSTER"
```

Keep this terminal open so the CLUSTER variable remains available.

## Step 2: Create the Admin login

### 2.1 Generate an Admin ServiceAccount token

```bash
ADMIN_TOKEN=$(kubectl create token admin -n default)
```

### 2.2 Add Admin credentials to kubeconfig

```bash
kubectl config set-credentials admin-user \
  --token="$ADMIN_TOKEN"
```

### 2.3 Create the Admin context

```bash
kubectl config set-context admin-context \
  --cluster="$CLUSTER" \
  --user=admin-user \
  --namespace=ns2
```

Admin credentials and context are now configured.

## Step 3: Create the Developer login

### 3.1 Generate a Developer token

```bash
DEV_TOKEN=$(kubectl create token developer -n default)
```

### 3.2 Add Developer credentials

```bash
kubectl config set-credentials developer-user \
  --token="$DEV_TOKEN"
```

### 3.3 Create the Developer context

```bash
kubectl config set-context developer-context \
  --cluster="$CLUSTER" \
  --user=developer-user \
  --namespace=ns2
```

Developer credentials and context are now configured.

## Step 4: Create the Fresher login

### 4.1 Generate a Fresher token

```bash
FRESHER_TOKEN=$(kubectl create token fresher -n default)
```

### 4.2 Add Fresher credentials

```bash
kubectl config set-credentials fresher-user \
  --token="$FRESHER_TOKEN"
```

### 4.3 Create the Fresher context

```bash
kubectl config set-context fresher-context \
  --cluster="$CLUSTER" \
  --user=fresher-user \
  --namespace=ns2
```

Fresher credentials and context are now configured.

## Step 5: Verify all contexts

```bash
kubectl config get-contexts
```

You should find these three contexts:

```text
admin-context
developer-context
fresher-context
```

The original administrator context will also remain in the list.

---

## Part B – Switch Between Users

Now the interesting part: switch between the three identities and perform real Kubernetes commands.

## A. Login as Admin

### 1. Switch to Admin

```bash
kubectl config use-context admin-context
```

### 2. Verify the current context

```bash
kubectl config current-context
```

Expected:

```text
admin-context
```

### 3. View Pods

```bash
kubectl get pods
```

Expected: Pods in ns2 are visible.

### 4. Create a Deployment

```bash
kubectl create deployment admin-app --image=nginx
```

Expected: Deployment is created successfully.

### 5. Scale the Deployment

```bash
kubectl scale deployment admin-app --replicas=3
```

Expected: Deployment is scaled to three replicas.

### 6. Create a Service

```bash
kubectl expose deployment admin-app --port=80 --type=ClusterIP
```

Expected: Service is created successfully.

### 7. Delete the test Deployment

```bash
kubectl delete deployment admin-app
```

Expected: Deployment is deleted successfully.

The Service created in the previous step is separate. Remove it too if you want to clean up the test:

```bash
kubectl delete service admin-app
```

**Admin demonstration:** Admin can manage the permitted application resources in ns2.

## B. Login as Developer

### 1. Switch to Developer

```bash
kubectl config use-context developer-context
```

### 2. Verify the current context

```bash
kubectl config current-context
```

Expected:

```text
developer-context
```

### 3. View Pods

```bash
kubectl get pods
```

Expected: Success.

### 4. View Deployments

```bash
kubectl get deployments
```

Expected: Success.

### 5. View Services

```bash
kubectl get services
```

Expected: Success.

### 6. View ConfigMaps

```bash
kubectl get configmaps
```

Expected: Success.

### 7. Try creating a Deployment

```bash
kubectl create deployment developer-app --image=nginx
```

Expected: Forbidden error.

### 8. Try deleting a Pod

First get a Pod name:

```bash
kubectl get pods
```

Then try:

```bash
kubectl delete pod POD_NAME
```

Replace POD_NAME with an actual Pod name.

Expected: Forbidden error.

**Developer demonstration:** Developer can view permitted application resources but cannot modify them.

## C. Login as Fresher

### 1. Switch to Fresher

```bash
kubectl config use-context fresher-context
```

### 2. Verify the current context

```bash
kubectl config current-context
```

Expected:

```text
fresher-context
```

### 3. View all namespaces

```bash
kubectl get namespaces
```

Expected: Success. Namespace objects are visible.

### 4. Try viewing Pods

```bash
kubectl get pods
```

Expected: Forbidden error.

### 5. Try viewing Deployments

```bash
kubectl get deployments
```

Expected: Forbidden error.

### 6. Try creating a Deployment

```bash
kubectl create deployment fresher-app --image=nginx
```

Expected: Forbidden error.

**Fresher demonstration:** Fresher can view namespace information but cannot access application resources.

## Step 4: Switch between users whenever required

Switch to Admin:

```bash
kubectl config use-context admin-context
```

Switch to Developer:

```bash
kubectl config use-context developer-context
```

Switch to Fresher:

```bash
kubectl config use-context fresher-context
```

Check the active identity at any time:

```bash
kubectl config current-context
```

---

# 7. EXPECTED RESULTS

| Operation in ns2 | Admin | Developer | Fresher |
|---|---|---|---|
| List namespaces | No | No | Yes |
| View Pods | Yes | Yes | No |
| View Deployments | Yes | Yes | No |
| View Services | Yes | Yes | No |
| View ConfigMaps | Yes | Yes | No |
| Create Deployment | Yes | No | No |
| Update Deployment | Yes | No | No |
| Delete Deployment | Yes | No | No |
| Create Service | Yes | No | No |
| Delete Pod | Yes | No | No |

**Important:** This matrix describes the permissions configured in this practical. Admin and Developer have namespace-scoped permissions in ns1, ns2, and ns3. Fresher has permission to view namespace objects, not the resources inside them.

---

# 8. USEFUL RBAC COMMANDS

These commands inspect the RBAC resources created in Practical 1.

### View ServiceAccounts

```bash
kubectl get sa -A
```

### View Roles

```bash
kubectl get role -A
```

### View ClusterRoles

```bash
kubectl get clusterrole
```

### View RoleBindings

```bash
kubectl get rolebinding -A
```

### View ClusterRoleBindings

```bash
kubectl get clusterrolebinding
```

### View resources in ns2

```bash
kubectl get all -n ns2
```

### Describe Admin RoleBinding

```bash
kubectl describe rolebinding admin-binding -n ns1
```

---

# 9. TROUBLESHOOTING AND IMPORTANT NOTES

## Problem 1: Forbidden – Cannot create a ServiceAccount token

The original administrator identity must have permission to create the `serviceaccounts/token` subresource.

Check that you are still using the original administrator context before generating tokens:

```bash
kubectl config current-context
```

If you have already switched to a restricted context, switch back to the original administrator context shown in:

```bash
kubectl config get-contexts
```

## Problem 2: Token expired

ServiceAccount tokens generated by `kubectl create token` are time-limited. The default requested lifetime is typically one hour, although the API server controls the actual expiration.

If a token expires, generate a new token and update the matching kubeconfig credentials.

Example for Admin:

```bash
ADMIN_TOKEN=$(kubectl create token admin -n default)

kubectl config set-credentials admin-user \
  --token="$ADMIN_TOKEN"
```

Repeat with the appropriate ServiceAccount and kubeconfig username for Developer or Fresher.

## Problem 3: The cluster variable is empty

If `echo "$CLUSTER"` returns nothing, get the cluster name again while using the original context:

```bash
CLUSTER=$(kubectl config view --minify -o jsonpath='{.contexts[0].context.cluster}')

echo "$CLUSTER"
```

Run the context creation commands again if necessary.

## Problem 4: Access denied when viewing application resources

Check that:

- The ServiceAccount exists.
- The correct RoleBindings or ClusterRoleBinding have been applied.
- The context is using the expected identity.
- The context's default namespace is ns2.

Check the current context:

```bash
kubectl config current-context
```

Check its configuration:

```bash
kubectl config view --minify
```

## Important Security Notes

- Do not print, publish, or commit ServiceAccount tokens.
- Do not upload a kubeconfig containing credentials to GitHub.
- Use short-lived tokens and regenerate them when they expire.
- KillerCoda playground sessions are temporary. A lab reset may remove cluster resources and local configuration.
- `kubectl config use-context` changes the active context in the current kubeconfig; it does not create a separate operating-system login.
- These ServiceAccount identities demonstrate Kubernetes authentication and authorization. They are not a complete production human-user identity-management solution.

---

# 10. WHAT WE LEARNED

After completing these two practicals, we understand:

1. What Kubernetes RBAC is.
2. Why RBAC is required in real-world projects.
3. What a ServiceAccount is.
4. Difference between Role and ClusterRole.
5. Difference between RoleBinding and ClusterRoleBinding.
6. How to assign different permissions to different identities.
7. How to provide Admin access.
8. How to provide Read-Only access.
9. How to provide Namespace-Only access.
10. How to generate ServiceAccount tokens.
11. How to create separate kubeconfig users and contexts.
12. How to switch between Admin, Developer, and Fresher.
13. How to verify actual access by running Kubernetes commands.

## REAL-WORLD USE CASE

In a production Kubernetes environment, different team members require different permissions:

- **Senior DevOps Engineers:** Manage application resources.
- **Developers:** View and monitor application resources.
- **New Employees:** Receive limited access based on their responsibilities.

Kubernetes RBAC helps organizations implement the **Principle of Least Privilege**.

> Give every identity only the permissions it needs to perform its job.

---

**END OF KUBERNETES RBAC AND ACTUAL USER LOGIN PRACTICAL**