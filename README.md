# goweb-app-devops-github-actions
Deploying go application through github actions and ArgoCD

In this project we will see the end to end deployment of go-web application in the cloud by using ci cd pipelines.

stage 1 : Deploying the go web application local

building the go web application :


```
go build -o main .
```

accessing locally using port 8080 :

```
http://localhost:8080
```
