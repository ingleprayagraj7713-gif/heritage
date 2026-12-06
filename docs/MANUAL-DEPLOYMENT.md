# Manual end-to-end deployment guide

This guide walks through running the Maharashtra Heritage Explorer locally and
deploying it to Amazon EKS from macOS. The EKS example is a test setup: it
publishes the frontend over plain HTTP and uses a single-replica PostgreSQL
database with a persistent volume. It does not configure TLS or managed
database backups.

## 1. What will be created

- **Amazon ECR:** private repositories for the backend and frontend images.
- **Amazon EKS:** one Kubernetes control plane and a managed node group with
  two `t3.medium` worker nodes in `us-east-1`.
- **EC2/VPC networking:** EKS cluster networking, subnets, security groups,
  and worker instances, created by `eksctl`.
- **AWS load balancer:** a public load balancer for the frontend Kubernetes
  Service on port 80.
- **Kubernetes resources:** namespace `heritage`, backend and frontend
  Deployments, an internal backend Service, a public frontend Service, and a
  PostgreSQL StatefulSet with persistent storage, and Secrets for database
  credentials and the backend signing key.

AWS charges for the EKS control plane, EC2 nodes, load balancer, image storage,
and network traffic while these resources exist. Delete them when finished;
cleanup commands are at the end of this guide.

## 2. Required software and access

You need:

- A Mac with [Homebrew](https://brew.sh/).
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) running.
- AWS CLI v2, `kubectl`, and `eksctl`.
- For local app checks only: Node.js 22/npm and Python 3.12.
- An AWS account with permissions to create ECR repositories, EKS clusters and
  node groups, IAM roles, CloudFormation stacks, EC2/VPC networking, and load
  balancers.
- An AWS profile with valid credentials in the same account and region as the
  cluster and ECR repositories.

Install the command-line tools if they are missing:

```bash
brew install awscli kubectl eksctl
brew install --cask docker
```

For optional local app checks, install Node.js and Python as well:

```bash
brew install node@22 python@3.12
export PATH="$(brew --prefix node@22)/bin:$(brew --prefix python@3.12)/bin:$PATH"
```

Open Docker Desktop, then check the tools:

```bash
docker version
docker info
aws --version
kubectl version --client
eksctl version
```

Configure AWS credentials using either:

```bash
aws configure
```

or, for AWS IAM Identity Center:

```bash
aws configure sso
aws sso login
```

Confirm which account and region your commands will use. Do not continue if
this is not the intended AWS account:

```bash
aws sts get-caller-identity
aws configure get region
```

Set the deployment values in the terminal you will use for the remaining
commands:

```bash
export AWS_REGION=us-east-1
export CLUSTER_NAME=heritage-test
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
```

If using a named AWS profile, add `--profile <profile-name>` to AWS CLI
commands, or set `export AWS_PROFILE=<profile-name>` before continuing.

## 3. Optional: test the project locally

From the project root, run the backend test:

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest
```

Run the frontend locally in a separate terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open <http://localhost:3000>. Stop the development server with `Ctrl+C`.

## 4. Create the ECR repositories

Create one repository for each image. The checks make these commands safe to
repeat if a repository already exists:

```bash
for repo in maharashtra-heritage-backend maharashtra-heritage-frontend; do
  if ! aws ecr describe-repositories \
    --region "$AWS_REGION" \
    --repository-names "$repo" >/dev/null 2>&1; then
    aws ecr create-repository \
      --region "$AWS_REGION" \
      --repository-name "$repo" \
      --image-scanning-configuration scanOnPush=true \
      --encryption-configuration encryptionType=AES256
  fi
done
```

Log Docker in to ECR:

```bash
aws ecr get-login-password --region "$AWS_REGION" |
  docker login --username AWS --password-stdin "$ECR_REGISTRY"
```

## 5. Create the EKS cluster and worker nodes

Create the cluster control plane first, without a node group:

```bash
eksctl create cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --without-nodegroup \
  --tags project=maharashtra-heritage-explorer,environment=test
```

Wait until AWS reports the control plane as active:

```bash
aws eks wait cluster-active \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Create two managed worker nodes:

```bash
eksctl create nodegroup \
  --cluster "$CLUSTER_NAME" \
  --name heritage-ng \
  --region "$AWS_REGION" \
  --nodes 2 \
  --node-type t3.medium \
  --managed
```

Configure `kubectl` and confirm that both nodes are ready:

```bash
aws eks update-kubeconfig \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --alias "$CLUSTER_NAME"
kubectl config use-context "$CLUSTER_NAME"
kubectl get nodes
```

If you already have an EKS cluster with worker nodes in this account and
region, skip cluster creation and update `kubectl` to use that cluster instead.
If `eksctl create cluster` continues waiting after `aws eks describe-cluster`
shows `ACTIVE`, run the node-group command in a second terminal; CoreDNS pods
can remain pending until worker nodes exist.

## 6. Build and push both images

Run from the project root. Docker Buildx builds images for both Apple silicon
(`linux/arm64`) and common EKS nodes (`linux/amd64`):

```bash
if docker buildx inspect heritage-multiarch >/dev/null 2>&1; then
  docker buildx use heritage-multiarch
else
  docker buildx create \
    --name heritage-multiarch \
    --driver docker-container \
    --use
fi

docker buildx inspect --bootstrap

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t "$ECR_REGISTRY/maharashtra-heritage-backend:test" \
  ./backend

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t "$ECR_REGISTRY/maharashtra-heritage-frontend:test" \
  ./frontend
```

Check that ECR has both tags:

```bash
aws ecr describe-images \
  --region "$AWS_REGION" \
  --repository-name maharashtra-heritage-backend
aws ecr describe-images \
  --region "$AWS_REGION" \
  --repository-name maharashtra-heritage-frontend
```

## 7. Configure and apply the Kubernetes resources

The manifests are split by resource: [namespace](../deploy/namespace.yaml),
[backend Deployment](../deploy/backend-deployment.yaml),
[backend Service](../deploy/backend-service.yaml),
[frontend Deployment](../deploy/frontend-deployment.yaml),
[frontend Service](../deploy/frontend-service.yaml), and their
[Kustomize configuration](../deploy/kustomization.yaml).

The checked-in [backend Deployment](../deploy/backend-deployment.yaml) and
[frontend Deployment](../deploy/frontend-deployment.yaml) currently point to
ECR account `730335609957` in `us-east-1`. If you are deploying in a different
account or region, edit both image URLs to use your `$ECR_REGISTRY` before
applying.

Run the following commands from the project root:

Create the namespace and both Secrets before applying the manifests. The
generated credentials are stored in Kubernetes and are not written into the
repository:

```bash
kubectl create namespace heritage --dry-run=client -o yaml |
  kubectl apply -f -

if ! kubectl get secret heritage-backend-secret -n heritage >/dev/null 2>&1; then
  kubectl create secret generic heritage-backend-secret \
    --namespace heritage \
    --from-literal=SECRET_KEY="$(openssl rand -hex 32)"
fi

if ! kubectl get secret heritage-db-secret -n heritage >/dev/null 2>&1; then
  kubectl create secret generic heritage-db-secret \
    --namespace heritage \
    --from-literal=POSTGRES_USER=heritage_app \
    --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 32)"
fi
```

Apply the separate YAML files together using the Kustomize configuration:

```bash
kubectl apply -k deploy/
kubectl rollout status statefulset/heritage-db -n heritage
kubectl rollout status deployment/heritage-backend -n heritage
kubectl rollout status deployment/heritage-frontend -n heritage
```

## 8. Verify and open the site

Check the pods, Services, and node status:

```bash
kubectl get nodes
kubectl get deployments,pods,services -n heritage -o wide
```

Both application pods should be `Running` and ready (`1/1`). Get the public
frontend address:

```bash
kubectl get service heritage-frontend -n heritage
export LB_HOST="$(kubectl get service heritage-frontend -n heritage \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')"
echo "http://${LB_HOST}/"
```

Open the printed `http://` address in a browser. AWS can take a few minutes to
provision the load balancer and its DNS name. Verify the home page and sample
places API:

```bash
curl -I "http://${LB_HOST}/"
curl -fsS "http://${LB_HOST}/api/places"
```

The backend has no public Service; check its health from inside the pod:

```bash
kubectl exec deployment/heritage-backend -n heritage -- \
  python -c 'import urllib.request; print(urllib.request.urlopen("http://127.0.0.1:8000/health").read().decode())'
```

## 9. Update the application later

After changing code, rebuild and push both images with the same `:test` tag
using the build commands above. Then restart the Deployments so Kubernetes
pulls the updated images:

```bash
kubectl rollout restart deployment/heritage-backend -n heritage
kubectl rollout restart deployment/heritage-frontend -n heritage
kubectl rollout status deployment/heritage-backend -n heritage
kubectl rollout status deployment/heritage-frontend -n heritage
```

## 10. Troubleshooting

- **`ImagePullBackOff`:** check that the image URLs in both Deployment files
  match your account/region and the ECR tags exist. The worker nodes must be
  able to pull images from ECR in that account.
- **CoreDNS pods pending / `eksctl` appears stuck:** confirm the EKS control
  plane is `ACTIVE`, then create the managed node group separately as shown in
  step 5. CoreDNS needs worker nodes to become ready.
- **Pods not ready:** inspect `kubectl describe pod -n heritage <pod-name>` and
  `kubectl logs -n heritage deployment/heritage-backend` or
  `kubectl logs -n heritage deployment/heritage-frontend`.
- **Backend reports a missing Secret:** create `heritage-backend-secret` and
  `heritage-db-secret` as shown in step 7, then restart the backend Deployment.
- **Database pod not ready:** inspect
  `kubectl describe pod -n heritage heritage-db-0` and
  `kubectl logs -n heritage heritage-db-0`. Confirm the database Secret exists
  and that the cluster has a default StorageClass for the 8Gi volume claim.
- **No load-balancer address:** check
  `kubectl describe service heritage-frontend -n heritage`. Confirm the worker
  cluster has public subnets tagged for load balancers and AWS networking
  permissions are available.
- **Site DNS does not resolve immediately:** wait a few minutes after the
  Service first shows an external hostname, then retry from a browser or run
  `curl -I "http://${LB_HOST}/"`.
- **Secret already exists:** the command above leaves it unchanged. To rotate
  it, update the Secret deliberately and restart the backend Deployment.

## 11. Clean up when finished

Delete the namespace first so Kubernetes can remove the public load balancer,
then delete the EKS cluster and node group:

Deleting the namespace also deletes the PostgreSQL PersistentVolumeClaim and
its data. Back up anything you need before running these commands.

```bash
kubectl delete namespace heritage --wait=true
eksctl delete cluster --name "$CLUSTER_NAME" --region "$AWS_REGION"
```

ECR repositories and their images are separate resources. Delete them only if
you no longer need the images:

```bash
aws ecr delete-repository \
  --region "$AWS_REGION" \
  --repository-name maharashtra-heritage-backend \
  --force
aws ecr delete-repository \
  --region "$AWS_REGION" \
  --repository-name maharashtra-heritage-frontend \
  --force
```

## Important limitations

- The frontend currently serves the bundled sample places itself; it does not
  call the backend. The backend is deployed separately and its health endpoint
  is available internally.
- The in-cluster PostgreSQL instance has one replica and persistent storage but
  no automated backups or high availability. Use a managed database before
  relying on it for production data.
- This setup is plain HTTP for testing only. Do not send sensitive data. Add a
  domain, TLS, managed database backups, and production secrets management
  before production use.
