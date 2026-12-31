### Pre-Requisite:

Complete the setup mentioned in `Practical - Nginx with TLS` lecture

### Study the default behaviour
```sh
kubectl get service -n ingress-nginx

curl -kv https://example.internal:<https-node-port>

curl -I http://example.internal:<http-node-port>
```
### Modify the Ingress
```sh
kubectl edit ingress demo-ingress
```
```sh
metadata:
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
```
- Note:
  - In older version of nginx ingress controller by default the settings was "false" as above.
  - But in newer version http to https redirection is by default, and if we want to stop it then need to make changes as mentioned above.

### Test the Setup
```sh
curl -I http://example.internal:<http-node-port>
```
