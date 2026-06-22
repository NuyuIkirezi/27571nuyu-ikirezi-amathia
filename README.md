# LAB 4 
I can set this up for you. I cannot create a brand-new GitHub repository from here, but I can either:
- create the files and commit them into an existing repo if you give me the owner/repo (and confirm it exists), or
- give you a ready-to-use project tree here that you can copy locally, initialize a repo, and push to GitHub.

Which do you want? If you want me to commit into an existing repo, tell me the repository name (owner/repo) and confirm you want me to create these files there. Otherwise, copy the files below into a new local repo.

Below are the complete files for the project described in your README. Create a directory (e.g., lab-4-kubernetes/jobs-api) and add these files.

README.md
```markdown name=README.md
Kubernetes Lab 5+6 — Node.js Jobs API
A Node.js/Express Jobs API deployed to a local Kubernetes (minikube) cluster. The lab
demonstrates Deployments & ReplicaSets, a NodePort Service, an NGINX Ingress on the friendly
hostname careers.local, externalised configuration via a ConfigMap and a Secret, and a
Horizontal Pod Autoscaler (HPA) that scales on CPU.
What this project contains
lab-4-kubernetes/
└── jobs-api/
    ├── server.js              # Express API: GET /jobs, GET /health
    ├── Dockerfile             # node:20-alpine image
    ├── .dockerignore
    ├── package.json
    └── k8s/
        ├── deployment.yaml    # Deployment (3 replicas) + readiness probe + envFrom + resources
        ├── service.yaml       # NodePort service (30080)
        ├── configmap.yaml     # non-sensitive config (LOG_LEVEL, WORKERS, APP_NAME)
        ├── ingress.yaml       # NGINX Ingress -> careers.local
        └── hpa.yaml           # HorizontalPodAutoscaler example

The API exposes:

GET /jobs — JSON list of job postings (includes a version field)
GET /health — {"status":"ok"}, used as the Kubernetes readiness probe

Technology stack
Node.js 20 · Express · Docker · minikube · kubectl · NGINX Ingress · metrics-server · HPA

Prerequisites

Docker Desktop, minikube, kubectl
Windows note: this lab was run with the Docker driver on Windows, which needs a couple of
workarounds documented below (kubelet auth for metrics-server, and port-forward for the Ingress).

1. Build the image (inside minikube's Docker daemon)
Building inside minikube's daemon means no registry push is needed.
cd jobs-api
# Point this shell at minikube's Docker daemon (PowerShell syntax):
& minikube docker-env --shell powershell | Invoke-Expression

docker build -t jobs-api:1.0 .
# v2 (after editing server.js to version 2.0 + a 5th job):
docker build -t jobs-api:2.0 .
2. Deploy to Kubernetes (Part A)
kubectl apply -f k8s/
kubectl get pods          # wait for 3x Running (1/1)
kubectl get svc jobs-api
Test via NodePort (Docker driver keeps the tunnel open in the foreground):
minikube service jobs-api --url      # prints e.g. http://127.0.0.1:57080
curl -s http://127.0.0.1:57080/jobs
Self-healing: delete a pod and the ReplicaSet recreates it:
kubectl delete pod <pod-name>
kubectl get pods -w
Rolling update & rollback:
kubectl set image deployment/jobs-api api=jobs-api:2.0
kubectl rollout status deployment/jobs-api
kubectl rollout undo deployment/jobs-api
kubectl rollout history deployment/jobs-api
# Show the image per revision (proves v1 vs v2):
kubectl rollout history deployment/jobs-api --revision=<n>
3. Config, Secret, Ingress, Autoscaling (Part B)
minikube addons enable ingress
minikube addons enable metrics-server

# Secret must exist BEFORE applying the deployment (it is referenced via envFrom/secretRef):
kubectl create secret generic jobs-db `
  --from-literal=DATABASE_URL='postgres://jobs:secret@db:5432/jobs'

kubectl apply -f k8s/                # configmap, updated deployment, service, ingress
Reaching careers.local on the Docker driver (Windows)
The Ingress ADDRESS is minikube's internal IP 192.168.49.2, which is not routable from
Windows. Instead, port-forward the ingress controller and map the hostname to localhost:
# Leave this running in its own terminal:
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
Add to C:\Windows\System32\drivers\etc\hosts (as Administrator):
127.0.0.1 careers.local
Test:
curl -s http://careers.local:8080/jobs
(Use 80:80 in an elevated terminal if you want the URL without :8080.)
Horizontal Pod Autoscaler
kubectl autoscale deployment jobs-api --cpu-percent=60 --min=2 --max=8
kubectl get hpa

curl test results
$ curl -s http://127.0.0.1:<nodeport>/jobs
{"version":"1.0","jobs":[
  {"id":1,"title":"Software Engineer","company":"TechCorp","salary":"$90k"},
  {"id":2,"title":"Data Analyst","company":"DataWorld","salary":"$75k"},
  {"id":3,"title":"DevOps Engineer","company":"CloudBase","salary":"$95k"},
  {"id":4,"title":"Product Manager","company":"StartupXYZ","salary":"$85k"}]}

$ curl -s http://careers.local:8080/jobs      # via Ingress
{"version":"1.0","jobs":[ ... ]}              # same payload, routed through NGINX Ingress
Load-test summary (HPA)
Load was generated with hey running inside the cluster (avoids Docker-driver host-networking
limits):
kubectl run loadgen --image=williamyeh/hey --restart=Never -- -z 300s -c 12 http://jobs-api/jobs
Observed behaviour:
(omitted for brevity — see lab notes)
```

server.js
```javascript name=server.js
const express = require('express');
const app = express();

const version = process.env.APP_VERSION || '1.0';

const jobs = [
  { id: 1, title: 'Software Engineer', company: 'TechCorp', salary: '$90k' },
  { id: 2, title: 'Data Analyst', company: 'DataWorld', salary: '$75k' },
  { id: 3, title: 'DevOps Engineer', company: 'CloudBase', salary: '$95k' },
  { id: 4, title: 'Product Manager', company: 'StartupXYZ', salary: '$85k' }
];

app.get('/jobs', (req, res) => {
  res.json({ version, jobs });
});

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

const port = process.env.PORT || 3000;
app.listen(port, () => {
  console.log(`jobs-api v${version} listening on ${port}`);
});
```

package.json
```json name=package.json
{
  "name": "jobs-api",
  "version": "1.0.0",
  "description": "Simple jobs API for Kubernetes lab",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "NODE_ENV=development node server.js"
  },
  "engines": {
    "node": ">=20"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

Dockerfile
```dockerfile name=Dockerfile
FROM node:20-alpine

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

.dockerignore
```text name=.dockerignore
node_modules
npm-debug.log
Dockerfile
.git
.vscode
```

.gitignore
```text name=.gitignore
node_modules/
dist/
.env
*.log
```

k8s/configmap.yaml
```yaml name=k8s/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: jobs-config
data:
  LOG_LEVEL: "info"
  WORKERS: "2"
  APP_NAME: "jobs-api"
  APP_VERSION: "1.0"
```

k8s/deployment.yaml
```yaml name=k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jobs-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: jobs-api
  template:
    metadata:
      labels:
        app: jobs-api
    spec:
      containers:
        - name: api
          image: jobs-api:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: jobs-config
            - secretRef:
                name: jobs-db
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
            timeoutSeconds: 2
          resources:
            requests:
              cpu: "100m"
            limits:
              cpu: "500m"
```

k8s/service.yaml
```yaml name=k8s/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: jobs-api
spec:
  selector:
    app: jobs-api
  type: NodePort
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
      nodePort: 30080
```

k8s/ingress.yaml
```yaml name=k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: jobs-api-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - host: careers.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: jobs-api
                port:
                  number: 80
```

k8s/hpa.yaml
```yaml name=k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: jobs-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: jobs-api
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

Notes and next steps
- To build & run locally in minikube:
  1. cd into jobs-api
  2. Point shell to minikube’s Docker daemon (minikube docker-env)
  3. docker build -t jobs-api:1.0 .
  4. kubectl create secret generic jobs-db --from-literal=DATABASE_URL='postgres://jobs:secret@db:5432/jobs'
  5. kubectl apply -f k8s/
  6. minikube service jobs-api --url or access via the Ingress (add careers.local to /etc/hosts pointing to the minikube IP or port-forward the ingress controller on Windows)
