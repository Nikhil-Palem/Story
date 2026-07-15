# Kubernetes Full Chat — Questions & Answers

---

## Q1. What is a pod and why it is designed, why cannot we directly run the containers inside the nodes itself?

**Answer:**

A Pod is the smallest deployable unit in Kubernetes — it's essentially a wrapper around one or more containers.

**Why not run containers directly on nodes?**

Because Kubernetes doesn't talk to containers directly. It needs an abstraction layer to manage things like networking, storage, and grouping. That layer is the Pod.

Think of it this way:
- 🏠 Node = the house (the machine)
- 📦 Pod = a room in the house
- 🧍 Container = a person living in that room

**Why Pods exist — the real reasons:**

1. **Shared networking** — All containers inside a Pod share the same IP address and can talk to each other via localhost. If containers ran directly on nodes, each would need its own IP.
2. **Tightly coupled containers** — Some containers must run together. Example: your app container + a log-collector sidecar.
3. **Shared storage** — Containers in a Pod can share the same volume.
4. **Consistent lifecycle management** — Kubernetes can start, stop, restart, and schedule the whole Pod as one unit.
5. **Abstraction from the container runtime** — Pod is a runtime-agnostic unit.

**One line:** A Pod is just a wrapper around your container that gives it an IP address, storage, and the ability to group with other containers.

---

## Q2. KinD Cluster Setup on EC2 — Full Steps

**Step 1 — Launch EC2 Instance**
- AMI: Ubuntu 22.04
- Instance type: t2.medium or higher (KinD needs at least 2 CPU, 2GB RAM)
- Storage: 20GB+
- Security group: Allow SSH (port 22)

**Step 2 — Connect to EC2**
```bash
ssh -i your-key.pem ubuntu@your-ec2-public-ip
```

**Step 3 — Install Docker**
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

**Step 4 — Install KinD**
```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind --version
```

**Step 5 — Install kubectl**
```bash
curl -LO "https://dl.k8s.io/release/$(curl -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

**Step 6 — Create cluster.yml**
```bash
cat > cluster.yml << EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
```

**Step 7 — Create cluster**
```bash
kind create cluster --name my-cluster --config cluster.yml
```

**Step 8 — Verify**
```bash
kind get clusters
kubectl get nodes
kubectl get pods -A
```

**Delete cluster**
```bash
kind delete cluster --name my-cluster
```

---

## Q3. ERROR: unknown kind cluster for apiVersion: kind.x-k8s.io/v1alpha4

**Cause:** KinD version is too old.

**Fix:**
```bash
sudo rm /usr/local/bin/kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind --version
```

---

## Q4. ERROR: yaml: unmarshal errors — mapping key "-role" already defined

**Cause:** You wrote `-role` instead of `- role` (missing space after dash).

❌ Wrong:
```yaml
  -role: control-plane
```

✅ Correct:
```yaml
  - role: control-plane
```

**Fix:**
```bash
rm cluster.yml
cat > cluster.yml << EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
```

---

## Q5. ERROR: connection to the server localhost:8080 was refused

**Cause:** kubectl doesn't know where your cluster is. kubeconfig is not set.

**Fix:**
```bash
# Check if cluster is running
kind get clusters

# Set kubeconfig
kind export kubeconfig --name my-cluster

# Verify
kubectl get nodes
kubectl config current-context
```

Should show: `kind-my-cluster`

---

## Q6. What does "context" mean?

**Answer:**

Context = telling kubectl which cluster to talk to.

Think of context like a TV remote:
- You have 3 TVs in your house
- The remote needs to know which TV to control
- You point it to one TV — that is the current context

Same way kubectl needs to know which cluster to talk to. The selected cluster = current context.

```bash
kubectl config current-context     # which cluster kubectl is pointing to now
kubectl config get-contexts        # all clusters kubectl knows about
```

---

## Q7. How to see logs, get inside container, port forward — same like Docker?

| Docker | Kubectl |
|--------|---------|
| `docker logs nginx` | `kubectl logs nginx -n first-namespace` |
| `docker logs -f nginx` | `kubectl logs -f nginx -n first-namespace` |
| `docker exec -it nginx bash` | `kubectl exec -it nginx -n first-namespace -- bash` |
| `docker inspect nginx` | `kubectl describe pod nginx -n first-namespace` |
| `docker ps` | `kubectl get pods -n first-namespace` |

**Port Forward to browser:**
```bash
kubectl port-forward pod/nginx 8080:80 -n first-namespace --address 0.0.0.0
```
Then open port 8080 in EC2 Security Group and access: `http://your-ec2-public-ip:8080`

---

## Q8. ERROR: no matches for kind "Deployment" in version "v1"

**Cause:** Used wrong apiVersion. Deployment needs `apps/v1` not `v1`.

| Kind | apiVersion |
|------|-----------|
| Pod | `v1` |
| Deployment | `apps/v1` |
| Service | `v1` |
| Namespace | `v1` |

**Fix:**
```yaml
apiVersion: apps/v1   # ✅ Correct
kind: Deployment
```

---

## Q9. If I write template in another file with same label does it work?

**No, it will not work.**

The template section must be inside the deployment file itself. Kubernetes does not read another file for the template. Keep everything in one file.

---

## Q10. ImagePullBackOff error — using local image

**Cause:** KinD cluster runs inside Docker containers and cannot see your EC2 local images directly.

**Fix:**
```bash
# Load your local image into KinD
kind load docker-image node-app:latest --name my-cluster
```

Also add `imagePullPolicy: Never` in deployment:
```yaml
containers:
  - name: node
    image: node-app:latest
    imagePullPolicy: Never
```

```
EC2 Machine
  ├── Your Docker images  ← node-app:latest lives here
  └── KinD Cluster (runs inside docker containers)
        └── Cannot see EC2's images directly ❌
```

---

## Q11. Job YAML and why it created two pods

**Correct Job YAML:**
```yaml
kind: Job
apiVersion: batch/v1
metadata:
  name: my-job
  namespace: my-namespace
spec:
  template:
    spec:
      containers:
        - name: run-one-job
          image: busybox:latest
          imagePullPolicy: Never
          command: ["sh", "-c", "echo hello && sleep 10"]
      restartPolicy: Never
```

**Common mistakes in job.yml:**
- `apiVersoin` → should be `apiVersion`
- Missing `template:` and `spec:` wrapper
- `"echo hello; && sleeep 10;"` → should be `"echo hello && sleep 10"`
- Must have `restartPolicy: Never`

**Why 2 pods created:**
First pod failed (image not loaded into KinD), Kubernetes retried by creating a new pod.

| Pods count | Meaning |
|-----------|---------|
| 1 pod | Job ran successfully |
| 2+ pods | First pod failed, Kubernetes retried |

**Fix:** Load busybox into KinD first:
```bash
docker pull busybox:latest
kind load docker-image busybox:latest --name my-cluster
```

---

## Q12. PV, PVC — is it true it doesn't create real space until pod is created?

**YES, you are correct!**

| Step | What happens | Real storage? |
|------|-------------|--------------|
| Create PV | Kubernetes just saves the info | No |
| Create PVC | Kubernetes searches and reserves a matching PV | No |
| Create Pod with PVC | Pod gets scheduled on a node, ONLY NOW real storage is created | YES |

**Local storage vs Cloud:**

| | Local Storage | Cloud (AWS EBS etc) |
|---|---|---|
| Storage location | On the node itself | Outside the node |
| Pod moves to another node | ❌ Data lost | ✅ Data safe |
| Real storage created when | Pod starts on node | PVC is created |

**Check PV/PVC:**
```bash
kubectl get storageclass
kubectl get pvc -n your-namespace
kubectl get pv
kubectl describe pvc your-pvc-name -n your-namespace
```

---

## Q13. ConfigMap, Secret and using them in Deployment

**ConfigMap:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
  namespace: my-namespace
data:
  APP_PORT: "3000"
  APP_ENV: "production"
  APP_NAME: "myapp"
```

**Secret:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
  namespace: my-namespace
type: Opaque
data:
  DB_PASSWORD: cGFzc3dvcmQxMjM=
  DB_USER: YWRtaW4=
```

Encode: `echo -n "password123" | base64`

**Use in Deployment:**
```yaml
envFrom:
  - configMapRef:
      name: my-config
  - secretRef:
      name: my-secret
```

**Apply in order:**
```bash
kubectl create namespace my-namespace
kubectl apply -f configmap.yml
kubectl apply -f secret.yml
kubectl apply -f deployment.yml
```

---

## Q14. Service YAML — short

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
  namespace: my-namespace
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
```

| Type | Access |
|------|--------|
| ClusterIP | Inside cluster only |
| NodePort | Access via node IP |
| LoadBalancer | Cloud load balancer |

---

## Q15. Node Affinity, NodeSelector — what is it and difference?

**NodeSelector — very simple:**
Just say "go to this node only". One condition, either matches or pod stays pending.
```yaml
nodeSelector:
  disktype: ssd
```

**Node Affinity — advanced version:**

Real life example:
- **NodeSelector** → "I want a house with a garden" — yes or no
- **Required Affinity** → "I MUST have garden AND 3 bedrooms AND in Chennai" — all must match or I won't take it ❌
- **Preferred Affinity** → "I prefer garden but if not available I'll still take the house" ✅

| | NodeSelector | Required Affinity | Preferred Affinity |
|---|---|---|---|
| Conditions | Only 1 | Multiple | Multiple |
| If not matched | Pending | Pending | Runs anywhere |
| Rule type | Hard | Hard | Soft |

**Label a node:**
```bash
kubectl label node my-cluster-worker disktype=ssd
```

**Required Affinity code:**
```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: disktype
              operator: In
              values:
                - ssd
```

**Preferred Affinity code:**
```yaml
affinity:
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
            - key: disktype
              operator: In
              values:
                - ssd
```

---

## Q16. What is the purpose of Service, Scheduler and everything in Kubernetes?

**Service:**
- Pods keep dying and getting new IPs
- Service gives a permanent IP/DNS that never changes
- Also does load balancing — spreads requests across pods
- kube-proxy is what makes this routing work behind the scenes ✅

**Scheduler:**
- Decides which node a pod should run on
- Looks at available nodes, checks CPU and RAM
- Places pod on the best fit node ✅

**Control Plane (the brain):**

| Component | Purpose |
|-----------|---------|
| API Server | Entry point — everything talks through this |
| Scheduler | Decides which node to put pods on |
| Controller Manager | Watches cluster, fixes things (if pod dies, recreates it) |
| etcd | Database — stores all cluster info |

**Worker Node (the muscle):**

| Component | Purpose |
|-----------|---------|
| kubelet | Runs on every node, starts/stops pods |
| kube-proxy | Handles networking and service routing |
| Container Runtime | Actually runs containers (Docker/containerd) |

**Objects you create:**

| Object | Purpose |
|--------|---------|
| Pod | Runs your container |
| Deployment | Manages pods, handles restarts and scaling |
| Service | Fixed IP, load balancing to pods |
| Namespace | Separate environments (like folders) |
| PV/PVC | Storage |
| ConfigMap | Store config/env variables |
| Secret | Store passwords/sensitive data |

---

## Q17. What is Headless Service and why use it?

**Normal Service:** One fixed IP → service sends request to any random pod. You don't know which pod gets the request. Good for stateless apps.

**Headless Service:** No single IP → DNS gives you each pod's IP directly. You can talk to a specific pod by name.

**Why needed — real example:**
Database cluster with 3 pods:
- pod-0 = Master (accepts writes)
- pod-1 = Slave (read only)
- pod-2 = Slave (read only)

With normal service → request goes to random pod ❌ — your write might go to a Slave.
With headless service → you can directly call `pod-0.my-service` → always reaches Master ✅

**Why not for Stateless apps:**
Every pod is identical. You don't care which pod handles the request. Normal service with load balancing is enough.

| | Normal Service | Headless Service |
|---|---|---|
| Fixed IP | Yes | No |
| Load balancing | Yes | No |
| Talk to specific pod | No | Yes |
| Used for | Stateless apps | Stateful apps (DB) |

---

## Q18. What if the main write pod (Master) gets crashed?

StatefulSet automatically restarts pod-0 with the same name and same storage. So DNS `pod-0.my-service` still works.

During the crash — writes will fail temporarily until pod-0 comes back.

**For production — databases handle this themselves:**
- pod-0 (Master) crashes ❌
- Database cluster detects it
- pod-1 (Slave) automatically becomes new Master ✅
- This is called leader election — the database does it, not Kubernetes

| Situation | Who handles it |
|-----------|---------------|
| Pod crashes and restarts | Kubernetes ✅ |
| Promoting slave to master | Database itself ✅ |
| Keeping same pod name/storage | StatefulSet ✅ |

---

## Q19. What is Annotations and URL rewriting?

**Annotations:**
Extra metadata you attach to a resource. Kubernetes itself does NOT use it — it's for external tools to read (like Nginx Ingress Controller).
Think of it as a sticky note on a resource.

**URL Rewrite explanation:**

`rewrite-target: /` (WRONG):
- User hits → `/api/login`
- Pod receives → `/`
- Everything becomes `/` — app gets confused ❌

`rewrite-target: /$2` (CORRECT):
- User hits → `/api/login`
- Pod receives → `/login`
- Only `/api` prefix removed, rest kept ✅

| rewrite-target | User hits | Pod receives | Result |
|---|---|---|---|
| / | /api/login | / | WRONG |
| /$2 | /api/login | /login | CORRECT ✅ |

**Who handles URL rewriting:**

| Thing | Who handles it |
|-------|---------------|
| Routing rules, paths | Ingress |
| Actually rewriting URLs | Ingress Controller (Nginx) |
| Load balancing to pods | Kube-proxy + Service |
| Does Kubernetes care? | ❌ No |

---

## Q20. What is Ingress?

**Problem without Ingress:**
You have 3 apps. Without Ingress you need 3 separate LoadBalancers — costs a lot of money 💸

**Ingress = One entry point for everything:**
```
User request → Ingress → /home → Service 1 → App 1
                       → /orders → Service 2 → App 2
                       → /payment → Service 3 → App 3
```

**Real life example:**
Think of Ingress as a security guard at a building entrance:
- "You're going to HR?" → 2nd floor
- "You're going to Finance?" → 3rd floor
- "You're going to IT?" → 4th floor

**Two things you need:**

| Thing | Purpose |
|-------|---------|
| Ingress resource | Your routing rules (yml file) |
| Ingress Controller | Actually does the routing (Nginx) |

**Install Nginx Ingress Controller for KinD:**
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

**Ingress YAML:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  namespace: my-namespace
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /home(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: home-service
                port:
                  number: 80
          - path: /orders(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: orders-service
                port:
                  number: 80
```

**For KinD — add extraPortMappings in cluster.yml:**
```yaml
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
```

---

## Q21. In KinD how to access without buying domain?

**Option 1 — Use EC2 IP directly (easiest):**
Remove the `host:` field from Ingress.
Access: `http://your-ec2-public-ip/home`

**Option 2 — Fake domain using /etc/hosts:**
```bash
sudo vim /etc/hosts
# Add: <your-ec2-public-ip>  my-app.com
```
Now `my-app.com` points to your EC2 IP locally.

---

## Q22. Can multiple services run on the same port?

**YES! Multiple Services CAN use same port.**

Each service has its own IP inside the cluster:
```
home-service    IP: 10.96.0.1  port: 80
orders-service  IP: 10.96.0.2  port: 80
payment-service IP: 10.96.0.3  port: 80
```

Same port but different IPs — no conflict ✅

Ingress doesn't care about port — it looks at the URL path to route to the right service.

Port conflict only happens on the SAME IP. Each service gets its own IP inside cluster.

---

## Q23. What is RBAC — Full Setup?

**RBAC = Role Based Access Control**
Controlling who can do what in your Kubernetes cluster.

**4 things in RBAC:**
1. ServiceAccount/User → WHO is doing it
2. Role → WHAT they can do
3. RoleBinding → CONNECTING who to what
4. Namespace → WHERE they can do it

**Step by step — Give Dev Access:**

**Step 1 — Create Namespace:**
```bash
kubectl create namespace dev
```

**Step 2 — role.yml:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: dev-role
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "services"]
    verbs: ["get", "list", "watch", "create", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "delete"]
```

**Step 3 — serviceaccount.yml:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dev-user
  namespace: dev
```

**Step 4 — rolebinding.yml:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-rolebinding
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: dev-user
    namespace: dev
roleRef:
  kind: Role
  name: dev-role
  apiGroup: rbac.authorization.k8s.io
```

**Step 5 — Get token:**
```bash
kubectl create token dev-user -n dev
```

**Step 6 — Dev sets up kubectl:**
```bash
kubectl config set-cluster my-cluster --server=https://<ec2-ip>:6443 --insecure-skip-tls-verify=true
kubectl config set-credentials dev-user --token=<paste-token>
kubectl config set-context dev-context --cluster=my-cluster --user=dev-user --namespace=dev
kubectl config use-context dev-context
```

**Verbs:**

| Verb | Meaning |
|------|---------|
| get | read one resource |
| list | read all resources |
| watch | watch for changes |
| create | create new resource |
| delete | delete resource |
| update | edit resource |
| * | everything |

**Role vs ClusterRole:**

| | Role | ClusterRole |
|---|---|---|
| Works in | One namespace only | Entire cluster |
| Use for | Dev, tester | Admin |

---

## Q24. Helm — What is it and how to create?

**Helm = Package manager for Kubernetes** (like npm for Node.js, apt for Ubuntu).

Instead of applying 10 yml files one by one, Helm bundles everything into one chart and installs with one command.

**Install:**
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

**Create a Chart:**
```bash
helm create my-chart
```

**Chart structure:**
```
my-chart/
  Chart.yaml        ← chart info
  values.yaml       ← default values
  templates/        ← all your yml files
    deployment.yaml
    service.yaml
```

**Chart.yaml:**
```yaml
apiVersion: v2
name: my-chart
description: My first helm chart
version: 0.1.0
```

**values.yaml:**
```yaml
replicaCount: 2
image: node-app:latest
port: 3000
namespace: my-namespace
```

**templates/deployment.yaml uses values:**
```yaml
replicas: {{ .Values.replicaCount }}
image: {{ .Values.image }}
```

**Common Helm commands:**
```bash
helm install my-app ./my-chart
helm install my-app ./my-chart --set replicaCount=5
helm upgrade my-app ./my-chart
helm uninstall my-app
helm list
helm repo add stable https://charts.helm.sh/stable
helm repo update
```

---

## Q25. What is CRD?

**CRD = Custom Resource Definition**
Creating your own resource type in Kubernetes. Like adding a new word to the Kubernetes dictionary.

Kubernetes has built-in: Pod, Deployment, Service. CRD lets you add your own like "Database".

**CRD definition:**
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.mycompany.com
spec:
  group: mycompany.com
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                engine:
                  type: string
                size:
                  type: string
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
```

**Use your new resource:**
```yaml
apiVersion: mycompany.com/v1
kind: Database
metadata:
  name: my-database
spec:
  engine: mysql
  size: 1Gi
```

```bash
kubectl get databases
kubectl describe database my-database
```

---

## Q26. Complete Kubernetes Concepts — All Definitions

**Core Objects:**

| Concept | Simple Definition |
|---------|------------------|
| Pod | Smallest unit, wrapper around container |
| Container | Your actual running app |
| Node | Physical/virtual machine where pods run |
| Cluster | Group of nodes managed by Kubernetes |
| Namespace | Folder to separate environments (dev, prod) |

**Workloads:**

| Concept | Simple Definition |
|---------|------------------|
| Deployment | Manages pods, handles restart and scaling for stateless apps |
| StatefulSet | Like deployment but for stateful apps (databases), keeps pod identity |
| DaemonSet | Runs one pod on every node (ex: log collector) |
| Job | Runs a pod once and exits |
| CronJob | Runs a job on a schedule (like cron in Linux) |
| ReplicaSet | Maintains desired number of pod copies (deployment manages this) |

**Networking:**

| Concept | Simple Definition |
|---------|------------------|
| Service | Fixed IP and load balancer for pods |
| ClusterIP | Service accessible only inside cluster |
| NodePort | Service accessible via node IP and port |
| LoadBalancer | Service accessible via cloud load balancer |
| Headless Service | No fixed IP, gives direct pod IPs via DNS |
| Ingress | Single entry point, routes traffic to services based on URL path |
| Ingress Controller | Actually implements ingress rules (ex: Nginx) |
| kube-proxy | Handles networking and service routing on each node |
| DNS | Kubernetes internal domain name system for services |

**Storage:**

| Concept | Simple Definition |
|---------|------------------|
| Volume | Storage attached to a pod |
| PersistentVolume (PV) | Actual storage defined in cluster |
| PersistentVolumeClaim (PVC) | Request for storage by a pod |
| StorageClass | Auto creates PV when PVC is requested |
| ConfigMap | Stores non-sensitive config as key-value |
| Secret | Stores sensitive data like passwords (base64 encoded) |

**Control Plane Components:**

| Concept | Simple Definition |
|---------|------------------|
| API Server | Front door of cluster, everything goes through it |
| Scheduler | Decides which node a pod runs on |
| Controller Manager | Watches cluster and maintains desired state |
| etcd | Database that stores all cluster data |
| Cloud Controller Manager | Connects cluster to cloud provider (AWS/GCP) |

**Node Components:**

| Concept | Simple Definition |
|---------|------------------|
| kubelet | Agent on each node, starts and stops pods |
| kube-proxy | Handles networking between services and pods |
| Container Runtime | Actually runs containers (Docker, containerd) |

**Scaling and Scheduling:**

| Concept | Simple Definition |
|---------|------------------|
| HPA | Auto scales pods based on CPU/memory usage |
| VPA | Auto adjusts CPU/memory limits of pods |
| NodeSelector | Simple way to put pod on specific node by label |
| Node Affinity | Advanced version of nodeSelector with more conditions |
| Taints | Mark a node to repel pods |
| Tolerations | Allow pod to run on tainted node |
| Resource Limits | Max CPU/memory a pod can use |
| Resource Requests | Min CPU/memory guaranteed for a pod |

**Security and Access:**

| Concept | Simple Definition |
|---------|------------------|
| RBAC | Controls who can do what in the cluster |
| Role | Defines permissions inside one namespace |
| ClusterRole | Defines permissions across entire cluster |
| RoleBinding | Connects a user to a role |
| ServiceAccount | Identity for pods to talk to Kubernetes API |

**Advanced:**

| Concept | Simple Definition |
|---------|------------------|
| Helm | Package manager for Kubernetes |
| Helm Chart | Package containing all yml files for an app |
| CRD | Add your own custom resource type to Kubernetes |
| Operator | App that manages complex stateful apps using CRDs |
| Annotations | Extra metadata on resources, read by external tools |
| Labels | Key-value tags used to identify and select resources |
| Selectors | Used to find resources by their labels |
| KinD | Run Kubernetes cluster locally using Docker containers |
| Context | Tells kubectl which cluster to talk to |

---

## Interview One-Liners

| Question | Answer |
|----------|--------|
| What is Kubernetes? | Tool to manage and run containers at scale automatically |
| What is a Pod? | Smallest deployable unit, wraps one or more containers |
| What is a Service? | Gives fixed IP and load balancing to reach pods |
| What is Ingress? | Single entry point that routes requests to right service by URL |
| What is Helm? | Package manager, installs everything with one command |
| What is RBAC? | Controls who can do what in the cluster |
| What is etcd? | Brain's memory, stores entire cluster state |
| What is kubelet? | Agent on every node that runs pods |
| What is kube-proxy? | Handles networking between services and pods |
| What is Scheduler? | Decides which node gets which pod |
| What is Controller Manager? | Watches and maintains desired state |
| What is API Server? | Front door of Kubernetes, everything goes through it |
| What is a Namespace? | Folder to separate environments like dev and prod |
| What is a ConfigMap? | Stores non-sensitive config like ports and env names |
| What is a Secret? | Stores sensitive data like passwords in base64 |
| What is a Headless Service? | Skip the middleman, talk directly to a specific pod |
| What is a CRD? | Teaching Kubernetes a new word — adding custom resource type |
| What is NodeSelector? | Simple label match to put pod on a specific node |
| What is Node Affinity? | Advanced nodeSelector with multiple conditions and soft/hard rules |
| What is a StatefulSet? | Like Deployment but keeps pod identity, used for databases |
| What is a DaemonSet? | Runs one pod on every node, used for log collectors |
| What is a PV? | Actual storage defined in cluster — just info, no real space yet |
| What is a PVC? | Request for storage — reserves a matching PV |
| What is a StorageClass? | Auto creates PV when a PVC is requested |
| What is Annotations? | Sticky notes on resources, read by external tools not Kubernetes |
| What is Context? | Tells kubectl which cluster to talk to |

---

*End of Kubernetes Full Chat Notes*
