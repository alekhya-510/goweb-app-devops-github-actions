# go-web-app-devops-github-actions
Deploying go application through CI/CD CI: github actions and CD : ArgoCD

In this project we will see the end to end deployment of go-web application in the cloud by using ci cd pipelines.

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
