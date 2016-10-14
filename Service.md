Service definiton, that handles the network connections.

1. Replace the serviceName
2. Ensuere the targetPort is the same as in the deployment


`touch <serviceName>-service.yml`
```
apiVersion: v1
kind: Service
metadata:
  name: k8s-con-da-multi-v1
  namespace: default
  labels:
    service: <serviceName>
spec:
  selector:
    service: <serviceName>
  type: LoadBalancer
  ports:
    - port: 80
      name: 8008
      targetPort: "8080"
```