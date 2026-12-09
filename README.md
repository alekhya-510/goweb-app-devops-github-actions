# go-web-app-devops-github-actions
Deploying go application through CI/CD CI: github actions and CD : ArgoCD

In this project we will see the end to end deployment of go-web application in the cloud by using ci cd pipelines.
The project is developed through CI/CD pipeline.CI implemented through github actions and CD implemented throgh ArgoCD.

1. Running the application locally
2. Writing a Dockerfile
3. Creating an EKS cluster
4. Writing Kubernetes manifests & Packaging with Helm
5. CI- Automating with GitHub Actions
6. CD- Deploying with ArgoCD 

**stage 1 : Running the application locally**

**Building the go web application :**

```
go build -o main .
```

**Running the server :**
```
go run main.go
```

**Accessing locally using port 8080 :**

```
http://localhost:8080
```

The server looks like this :
![](/images/go-web-local.jpg)

**Stage 2: Writing the Dockerfile:**

The Dockerfile uses a multi-stage build. The first stage compiles the Go binary, and the second stage copies only that binary into a distroless image. The final image is much smaller, which means faster pulls when Kubernetes schedules pods. It also contains no shell or package manager, which reduces the attack surface.
Dockerizing the application and dependencies.

**Building Dockerfile :**
```
docker build -t alekhya510/basic-go-app:v1 .
```
**Login and Pushing to Dockerhub:**

```
docker login

docker push alekhya510/basic-go-app:v1
```

**Stage 3 : Creating the eks cluster :**

Creating the cluster in aws :
The cluster creation will take around 30 mins.

```
eksctl create cluster --name go-web-app --region us-east-1

```
Cluster created as below:

![](images/eks-cluster.jpg)


![](images/eks-cluster-1.jpg)

**Stage 4 :Writing k8's manifests and packaging with Helmcharts:**

Once cluster ready In this stage, we deploy the application with plain manifests applied through kubectl. This shows what each object does before we move to Helm. 

Helm lets you reuse one chart across environments by changing only the values file, so the same templates can deploy to dev, staging, and production.

Once helm installed , we can create helm charts :

```
helm create go-web-app
```
Once the chart is ready, we can confirm that the manifests were converted into Helm templates and installed on the cluster.

```
kubectl get all
kubectl get ingress
```

![](images/helm-chart.jpg)

![](images/helm-install1.jpg)

![](images/helm-install.jpg)

To reach the application from outside the cluster, we install the Nginx Ingress controller. It creates an AWS load balancer that forwards requests to the Ingress rules, which route them to the go-web-app Service.

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.1/deploy/static/provider/aws/deploy.yaml
```
![](images/ingress-controller.jpg)

We need to map the load balancer IP to the host in the Ingress in the local /etc/hosts file.

```
nslookup a51d62571488040e6aa550140f43def4-cd321d7aeba66d44.elb.us-east-1.amazonaws.com
```

We can see that AWS Network Load Balancer created to access the application externally :

![](images/alb.jpg)

Accessing the application the url go-web-app.local

![](images/accessing-application.jpg)

**5. CI- Automating with GitHub Actions**

The CI pipeline (.github/workflows/ci.yaml) runs on every push to main. It skips changes to helm/, k8s/, and README.md, so the tag update doesn't trigger another build. It has four jobs:

1. build: compiles the application with go build.
2. Code-Quality: runs static analysis with golangci-lint. We fixed the issues it reported.
3. push: builds the Docker image and pushes it to Docker Hub, tagged with the GitHub run ID.
4. update-helm-chart: sets the new tag in helm/go-web-app/values.yaml and commits it to main. ArgoCD deploys this change in next stage.

CI pipeline result :
The CI pipeline runs successfully on every push to main. It builds the application, runs static analysis, pushes the image to Docker Hub, and commits the new tag to helm/go-web-app/values.yaml.


![](images/ci-pipeline.jpg)

**6.CD-Deploying Gitops approach with ArgoCD**

ArgoCD watches the Git repository for changes. When CI commits a new image tag to helm/go-web-app/values.yaml, ArgoCD detects the change and applies it to the EKS cluster. By default, it checks the repository about every three minutes.

Installing Argocd operator :
```
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
Once Argocd operator created change the type of service to Loadbalancer:

```
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
```
We can get the lb url as below :
```
kubectl get svc argocd-server -n argocd
```
Argocd UI :

![](images/argocd.jpg)

The default user name is admin and initial password can be accessed from secret argocd-initial-admin-secret , later it is to be decoded.

Through argocd ,we have deployed the application can be able to access the same 

![](images/Argocd-cluster.jpg)

![](images/final-deployment.jpg)

With this the project is finished.The end !
