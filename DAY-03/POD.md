

# What is a Pod?

* A **Pod** is the smallest deployable unit in Kubernetes.
* It is the basic unit of scheduling in Kubernetes.
* A Pod always runs on a **Node**.
* In a Kubernetes cluster, a Pod represents a running process.
* Inside a Pod, you can have **one or more containers**.
* All containers inside a Pod:

  * Share the same **Network IP**
  * Share **Storage volumes**
  * Share **Network namespace**
  * Share other Pod-level configurations
* A Pod is a group of one or more containers running on a Node.

---

# Pod Lifecycle

1. Create a Pod request using a local Pod definition file.
2. The API Server stores Pod information in **etcd**.
3. The Scheduler finds the unscheduled Pod and assigns it to a Node.
4. The Kubelet on that Node detects the scheduled Pod.
5. Kubelet instructs the container runtime (Docker/containerd) to start containers.
6. The entire lifecycle state of the Pod is stored in **etcd**.

---

# Pod Concepts

* Pods are **ephemeral** (short-lived).
* If a Pod dies, it will **not automatically move to another node**.
* You should NOT directly create Pods for production.
* Instead, use controllers:

  * ReplicaSet
  * Deployment
  * DaemonSet
  * StatefulSet
* These controllers ensure Pods stay running.

---

# Pod Models

## 1️ One Container per Pod (Most Common Model)

* Most widely used pattern.
* Pod acts as a wrapper around a single container.
* Kubernetes manages Pods, not containers directly.

---

## 2️ Multi-Container Pod (Sidecar Pattern)

* A Pod can have multiple containers.
* One container is the **Primary Application Container**.
* Other containers are **Sidecar Containers**.
* Sidecars enhance functionality.

Examples:

* Log shippers
* Monitoring agents
* Config watchers
* Proxy containers

All containers share:

* Same IP
* Same storage
* Same network namespace

---

# How to List Kubernetes Objects

## List all API resources

```
kubectl api-resources
```

## List namespace-level resources

```
kubectl api-resources --namespaced=true
```

## List cluster-level resources

```
kubectl api-resources --namespaced=false
```

---

# Pod YAML Syntax

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: <pod-name>
  labels:
    <key>: <value>
  namespace: <namespace-name>
spec:
  containers:
  - name: <container-name>
    image: <registry/repo:tag>
    ports:
    - containerPort: <port-number>
    env:
    - name: <ENV_NAME>
      value: <value>
```

Save file:

```
app1.yaml
```

Apply:

```
kubectl apply -f app1.yaml
```

---

# Example 1 – Nginx Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  namespace: test-ns
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```

---

# Example 2 – Java Web App Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: javawebappTest
  labels:
    app: javawebappTest
  namespace: test-ns
spec:
  containers:
  - name: javawebapp1
    image: kkeducation123456/maven-web-app:1.2
    ports:
    - containerPort: 8080
```

---

# Example 3 – MongoDB Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mongopod
  namespace: db-ns
spec:
  containers:
  - name: mongodbcontainer
    image: mongo
    ports:
    - containerPort: 27017
```

---

# Useful Commands

## Describe a Pod

```
kubectl describe pod <podName> -n <namespace>
```

---

# Interview Questions

### Q1: Before starting a Pod, how to do sanity check?

**Answer:**

```
kubectl apply -f abc.yaml -v=8
```

This shows detailed debug output for troubleshooting.

You can also validate YAML using:

```
kubectl apply --dry-run=client -f abc.yaml
```

---

### Q2: On which worker node is my Pod running?

```
kubectl get pods -o wide
```

This shows the NODE column.

---

### Q3: What is the meaning of 1/1, 2/2, 1/2, 0/1?

* 1/1 → 1 container inside Pod, and it is running.
* 0/1 → 1 container inside Pod, and it is NOT running.
* 2/2 → 2 containers, both are running.
* 1/2 → 2 containers, only 1 is running.

Format:

```
READY = Running Containers / Total Containers
```

---

# Assignment – Create Pods

Below are sample Pod definitions for:

* Tomcat
* Jenkins
* MongoDB

---

## Tomcat Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tomcat-pod
  namespace: app-ns
spec:
  containers:
  - name: tomcat-container
    image: tomcat:9.0
    ports:
    - containerPort: 8080
```

---

## Jenkins Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: jenkins-pod
  namespace: devops-ns
spec:
  containers:
  - name: jenkins-container
    image: jenkins/jenkins:lts
    ports:
    - containerPort: 8080
```

---

## MongoDB Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mongo-pod
  namespace: db-ns
spec:
  containers:
  - name: mongo-container
    image: mongo
    ports:
    - containerPort: 27017
```

---

# Important Notes

* Pods are temporary.
* Never use Pods directly in production.
* Always use Deployments or StatefulSets.
* Pods get a new IP if recreated.
* If a Node fails, the Pod is lost unless managed by a controller.


