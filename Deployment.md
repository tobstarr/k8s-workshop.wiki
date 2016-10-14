This is a small deployment resource.

1. Replace serviceName, containerName, imageUrl, imageVersion.
2. Ensure containerPort is the same port that gets exposed by your application


`touch <serviceName>-deployment.yml`
```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: default
spec:
  replicas: 1
  template:
    metadata:
      labels:
        service: <serviceName>
    spec:
      containers:
      - name: <containerName>
        image: <imageUrl>:<imageVersion>
        ports:
        - containerPort: 8080
```