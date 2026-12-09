# go-web-app-devops-github-actions
Deploying go application through CI/CD CI: github actions and CD : ArgoCD

In this project we will see the end to end deployment of go-web application in the cloud by using ci cd pipelines.
The project is developed through CI/CD pipeline.CI implemented through github actions and CD implemented throgh ArgoCD.

1. Deploying application local.
2. Developing docker file.
3. Creating eks cluster.
4. Creating k8's manifests.
5. Installing k8's through helm charts.

**stage 1 : Deploying the go web application local**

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

**Stage 2: Developing Dockerfile:**

Dockerizing the application and dependencies.In this docker file is developed throgh multi stage this saves lots of memory and adopting distroless images,exposing the application through 8080 port.

**Building Dockerfile :**
```
docker build -t alekhya510/basic-go-app:v1 .
```
**Pushing to Dockerhub:**

```
docker push alekhya510/basic-go-app:v1
```

**Stage 3 : Creating eks cluster :**

Creating cluster in aws :

```
eksctl create cluster --name go-web-app --region us-east-1

```
Cluster created as below:

![](images/eks-cluster.jpg)


![](images/eks-cluster-1.jpg)
