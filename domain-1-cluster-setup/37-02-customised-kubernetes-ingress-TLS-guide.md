# Public HTTPS Certificates for On-Premises Kubernetes Ingress

For an internet-facing application on an on-premises Kubernetes cluster, use a **publicly trusted TLS server certificate**, not a Kubernetes client-authentication certificate.

Example URL: `https://app.company.com`

You need:
- `tls.crt`: a CA-signed server certificate (including intermediate chain where applicable).
- `tls.key`: its matching private key.
- Public DNS and networking that reach your Ingress Controller.

The filenames `client.crt` and `client.key` are technically possible, but `tls.crt` and `tls.key` are conventional for server HTTPS.

## 1. Traffic flow

Internet user → Public DNS → Firewall / Load Balancer → Kubernetes Ingress Controller → Service → Application Pod

The browser validates the certificate's trust chain, hostname, and validity period.

## 2. Certificate providers

| Provider | Cost | Production use |
|---|---|---|
| Let's Encrypt | Free | Yes |
| DigiCert | Paid | Yes |
| Sectigo | Paid | Yes |
| GlobalSign | Paid | Yes |

**Recommendation:** Let's Encrypt with cert-manager for automated issuance and renewal, or a commercial CA if company policy requires it.

## 3. Option A: Commercial CA

### Generate a private key

```bash
openssl genrsa -out tls.key 3072
chmod 600 tls.key
```

### Generate a CSR

```bash
openssl req -new   -key tls.key   -out app.company.com.csr   -subj "/CN=app.company.com"   -addext "subjectAltName=DNS:app.company.com"
```

Submit `app.company.com.csr` to your CA and complete domain validation. Keep `tls.key` private.

### Prepare the signed chain

After receiving your server and intermediate certificates, concatenate them in leaf-to-intermediate order:

```bash
cat server.crt intermediate.crt > tls.crt
```

### Create a TLS Secret

```bash
kubectl create namespace production --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret tls app-tls   --cert=tls.crt   --key=tls.key   -n production
```

## 4. Configure Ingress

Assumes a compatible Ingress Controller with class `nginx`, and a Service named `app-service` in namespace `production`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - app.company.com
    secretName: app-tls
  rules:
  - host: app.company.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-service
            port:
              number: 80
```

Save as `ingress.yaml`, then:

```bash
kubectl apply -f ingress.yaml
```

## 5. Option B: Let's Encrypt and cert-manager

Install cert-manager using its official installation instructions first. For HTTP-01 validation, configure this ClusterIssuer:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    email: admin@company.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          ingressClassName: nginx
```

Save as `clusterissuer.yaml` and apply:

```bash
kubectl apply -f clusterissuer.yaml
```

Add this annotation to the Ingress metadata, and retain the `spec.tls` hosts and `secretName` configuration:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

cert-manager can then request and renew the TLS certificate and manage the Secret. HTTP-01 requires public inbound port 80 to reach the challenge endpoint. If that is not possible, consider DNS-01 validation instead.

## 6. On-premises networking checklist

| Requirement | Example |
|---|---|
| Public domain | `app.company.com` |
| Public IP | Organization's internet-facing IP |
| DNS A record | Points to that public IP |
| Firewall | Allows inbound TCP 443 |
| Load balancer / NAT | Routes to Ingress Controller |
| Ingress Controller | Installed and healthy |
| TLS Secret | Signed certificate and matching key |
| HTTP-01 validation | Public TCP 80 reachable, if used |

## 7. Verify HTTPS

```bash
curl -Iv https://app.company.com
```

```bash
openssl s_client   -connect app.company.com:443   -servername app.company.com   -showcerts
```

Also check the browser certificate details and ensure the hostname matches.

## 8. Recommended rollout

1. Use a company-owned public domain.
2. Configure DNS, firewall, and load-balancer routing.
3. Deploy a supported Ingress Controller.
4. Install cert-manager.
5. Configure Let's Encrypt HTTP-01 or DNS-01.
6. Reference the generated Secret in the Ingress.
7. Monitor HTTPS and certificate renewal.

**Architecture question:** Does the on-premises cluster have a public IP, or is it behind a corporate firewall using private addresses such as `192.168.x.x` or `10.x.x.x`? This determines the correct external routing and validation setup.
