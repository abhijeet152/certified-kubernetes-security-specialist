# How Let's Encrypt Knows Which Kubernetes Domain to Sign

Let's Encrypt knows the domain because **cert-manager sends the requested DNS name in an ACME certificate order**. In an annotated Kubernetes Ingress, cert-manager gets the name from `spec.tls.hosts`, not from the `ClusterIssuer`.

## 1. Specify the domain in an Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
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

Three key fields:

- `spec.tls.hosts`: domain(s) to include in the certificate, such as `app.company.com`.
- `spec.tls.secretName`: Kubernetes Secret (`app-tls`) where the resulting certificate and key are stored.
- `cert-manager.io/cluster-issuer`: selects the issuer (`letsencrypt-prod`).

The Secret contains `tls.crt` and `tls.key`.

## 2. What the ClusterIssuer does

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

The ClusterIssuer specifies the ACME server, account, and challenge method. It does **not** specify the application's domain.

## 3. How HTTP-01 domain validation works

Assume `app.company.com` resolves to your organization's public endpoint. For illustration, use documentation-only IP `203.0.113.10`.

1. **Public DNS:** An A record points `app.company.com` to `203.0.113.10`.
2. **Request:** cert-manager detects the annotated Ingress, creates certificate request resources, and asks Let's Encrypt for `app.company.com`.
3. **Challenge:** cert-manager exposes a temporary HTTP endpoint such as `http://app.company.com/.well-known/acme-challenge/<token>`.
4. **Verification:** Let's Encrypt resolves the domain and requests the token over public TCP port 80. A correct response proves control of the domain.
5. **Signing:** cert-manager finalizes the ACME order with a CSR for the requested DNS name; Let's Encrypt issues the certificate.
6. **Storage:** cert-manager creates or updates Secret `app-tls` in namespace `production` with `tls.crt` and `tls.key`. The Ingress Controller presents the certificate over HTTPS.

## 4. Multiple domains

A single certificate can include multiple Subject Alternative Names (SANs):

```yaml
tls:
- hosts:
  - app.company.com
  - api.company.com
  - dashboard.company.com
  secretName: company-tls
```

Let's Encrypt must validate control of each requested name. Corresponding Ingress routing rules should also be configured for the applications.

## 5. Verify requests and certificates

```bash
kubectl get certificates -n production
kubectl describe certificate app-tls -n production
kubectl get orders -n production
kubectl get challenges -n production
kubectl get secret app-tls -n production
```

## 6. On-premises: HTTP-01 versus DNS-01

| HTTP-01 | DNS-01 |
|---|---|
| Validates using an HTTP challenge endpoint | Validates using a DNS TXT record |
| Requires public TCP port 80 access | Does not require inbound HTTP access |
| Good for publicly reachable Ingress | Good for private clusters behind firewalls |
| Cannot validate wildcard names | Supports wildcard names |

For DNS-01, cert-manager can automate updates to `_acme-challenge` TXT records through a supported DNS provider integration. Your DNS zone must be publicly verifiable by Let's Encrypt.

## Summary

1. **Ingress:** Identifies the domain and Secret.
2. **cert-manager:** Requests and manages the certificate.
3. **ClusterIssuer:** Chooses Let's Encrypt and validation method.
4. **Let's Encrypt:** Verifies domain control and signs the certificate.
5. **Secret:** Stores the certificate and private key.
6. **Ingress Controller:** Uses the Secret for HTTPS.

**Key point:** Let's Encrypt does not discover your application automatically. cert-manager explicitly requests the domain listed in the Ingress. For on-premises clusters without public inbound HTTP access, consider DNS-01 validation.
