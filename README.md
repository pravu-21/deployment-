apiVersion: apps/v1
kind: Deployment
metadata:
     name: my-deployment
spec:
  replicas: 4
  selector:
     matchLabels:
             apps: nginx
  template:
   metadata:
        name: nginx1
        labels:
           apps: nginx
   spec:
     containers:
          - name: nginx
            image: nginx:latest
            ports:
             - containerPort: 80
