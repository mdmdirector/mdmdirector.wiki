The following is a high level example unsupported & only meant to provide some indication of deployment stratagies.


## Resources

The MDMDirector deployment consists of a few Kubernetes resources:

- `mdmdirector-webserver` deployment: This deployment ensures the mdmdirector webserver is running and ready to receive requests.
- `mdmdirector-loadbalancer` service" This is a basic load balancer for routing traffic to the `mdmdirector-webserver` pods

### Creating Secrets

The recommended method for creating secrets is to save the secret values into files, and then create the secret resources using the `kubectl create secret` command. 

```shell 
$ # Create a number of secrets for use 
$ vim db-username.txt db-password.txt 
$ # Create DB secret resource
$ kubectl create secret generic mdmdirector-postgress --from-file=address=db-password.txt --from-file=database=db-username.txt
```

[Service](https://kubernetes.io/docs/concepts/services-networking/service/)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mdmdirector-loadbalancer
  labels:
      app: mdmdirector-loadbalancer
spec:
  type: LoadBalancer
  ports:
    - name: proxy-http
      port: 8000
      targetPort: 8000
      protocol: TCP
  selector:
      app: mdmdirector-webserver
```


Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mdmdirector-webserver
  labels:
    app: mdmdirector-webserver
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mdmdirector-webserver
  template:
    metadata:
      labels:
        app: mdmdirector-webserver
    spec:
      volumes:
        - name: mdmdirector-signing
          secret:
            secretName: mdmdirector-signing
      containers:
      - name: mdmdirector-webserver
        image: mdmdirector/mdmdirector:tag
        command: ["/usr/bin/run.sh"]
        ports:
          - containerPort: 8000
        volumeMounts:
          - name: mdmdirector-signing
            mountPath: "/secrets/mdmdirector-signing"
            readOnly: true
        env:
          - name: DB_PORT
            value: 5432
          - name: DB_NAME
            value: "postgress"
          - name: DB_PASSWORD
            valueFrom:
              secretKeyRef:
                name: mdmdirector-db-password
                key: db-password
          - name: DB_USER
            valueFrom:
              secretKeyRef:
                name: mdmdirector-db-username
                key: db-username
```


