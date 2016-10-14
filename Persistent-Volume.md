We start by creating a persistent disk on gce.


This can be done via gcloud (Replace serviceName):
`gcloud compute disks create --size=100GB --zone=europe-west1-b <serviceName>-disk`

Now merge the following to your deployment:

```
spec:
  volumes:
    - name: <serviceName>-disk
      gcePersistentDisk:
        pdName: <serviceName>-disk
        fsType: ext4
```

```
spec:
  containers:
  - image: ...
    volumeMounts:
    - mountPath: /data
      name: <serviceName>-disk
```
