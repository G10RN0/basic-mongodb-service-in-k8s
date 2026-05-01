
# Simple mongodb with express on k8s

This project ready to go mongodb service with mongo express on k8s.


I created it for testing my skills in k8s

## Deployment

To deploy this project run

```
  minikube start
```
then deploy storage and secrets:
```
  kubectl apply -f database-class.yaml
  kubectl apply -f database-config.yaml   
  kubectl apply -f secret-config.yaml
```
next deploy mongodb and mongo express:
```
  kubectl apply -f mongodb-config.yaml
  kubectl apply -f mongoexpress-config.yaml
```
and lastly deploy ingress:
```
  kubectl apply -f ingress.yaml
```

## Access
to access mongo express service we must:

1.Map the Hostname:

Add the following line to your `/etc/hosts` (Linux/macOS) or `C:\\Windows\\System32\\drivers\\etc\\hosts` (Windows) file:
`127.0.0.1 mongo.express.local`

2.Start tunnel(minikube only):
```
minikube tunnel
```
3.Visit UI:

open browser visit this website: `http://mongo.express.local`
