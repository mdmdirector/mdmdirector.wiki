:warning: The following is a high-level example first of all and this should not be regarded as a complete as the guide cannot account for your environment or internal operations.

## Resources

The MDMDirector deployment consists of a few Kubernetes resources:

- `mdmdirector-webserver` deployment: This deployment ensures the mdmdirector webserver is running and ready to receive requests.
- `mdmdirector-loadbalancer` service" This is a basic load balancer for routing traffic to the `mdmdirector-webserver` pods

### Creating Secrets

The recommended method for creating `kuberneetes secrets` is to save the secret values into files, and then create the secret resources using the `kubectl create secret` command.

_Note kuberneetes secrets are not secret they're just stored as base64 encoded values and you consider the use of unsafe please consider other secret storage mechanisms such as [Hashicorp Vault]_

#### DB Connection

```shell
# Create the database username and password
echo -n password > db-password.txt
echo -n username > db-username.txt
# Create DB secret resource
kubectl create secret generic mdmdirector-secrets --from-file=address=db-password.txt --from-file=database=db-username.txt
```

#### Director Password

## mdmdirector-service

The following is a basic deployment exposing port 8000 to the outside of the cluster, this may be your lan or the internet depending on how your environment is setup, ensure this is as you expect.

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

## mdmdirector-webserver

The following is a basic deployment consisting of secrets volumes created above and assumes you're enabling autosigning.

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
