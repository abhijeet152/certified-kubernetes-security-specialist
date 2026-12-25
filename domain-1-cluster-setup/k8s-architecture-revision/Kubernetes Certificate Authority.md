# Certificate Authority (CA) in Kubernetes: Complete CKS Study Guide

This guide explains certificate authorities, TLS, certificate creation, Kubernetes PKI, verification, troubleshooting, and CKS exam concepts. Commands are intended for a **lab** unless otherwise stated.

## 1. What is a Certificate Authority?

A **Certificate Authority (CA)** is an entity trusted to issue and digitally sign X.509 certificates. A certificate binds a public key to an identity (such as a DNS name or Kubernetes client username). A client that trusts the CA can verify the certificate signature and decide whether to trust that identity.

**Analogy:** A CA is like a passport issuer: the certificate is the passport and the CA signature makes the document verifiable. Trusting the issuer does **not** automatically grant access to every resource.

Common files:

- `ca.key`: CA private signing key, **secret**.
- `ca.crt`: CA certificate with public key, distributed to relying parties.
- `apiserver.key`: API server private key, **secret**.
- `apiserver.crt`: API server certificate, signed by the CA.

A root CA certificate is usually self-signed; it becomes trusted only when a system explicitly configures it as a trust anchor.

## 2. Why do we need a CA?

Without authenticated certificates, a client could be tricked into connecting to an impostor API server or etcd endpoint. A CA lets components validate who they are communicating with.

- **Authentication:** Validate a server's identity and, with mutual TLS, a client's identity.
- **Trust at scale:** Trust one CA certificate rather than manually trusting each component's certificate.
- **Secure TLS:** Authenticated key exchange enables encrypted and integrity-protected connections. The CA itself does not encrypt network traffic.
- **Lifecycle management:** Issue, rotate, and replace certificates in a controlled manner.

**CA trust is not authorization:** Kubernetes RBAC determines what an authenticated identity may do.

## 3. How does a CA work?

Example: `kubectl` connects to `https://api.example.com:6443`.

1. An administrator creates a CA private key and CA certificate.
2. The API server creates its own private key and a **Certificate Signing Request (CSR)** containing its public key and requested identity.
3. The CA checks the request according to its issuance policy and signs an X.509 certificate.
4. The API server presents that certificate during the TLS handshake.
5. `kubectl` verifies the signature chain against its configured trusted CA, checks certificate validity, server authentication usage, and the DNS/IP name in the **Subject Alternative Name (SAN)**.
6. TLS establishes encrypted communication if verification and handshake succeed.
7. `kubectl` supplies client credentials (client certificate, token, or another configured mechanism); Kubernetes authenticates and authorizes the request.

**Failure example:** `x509: certificate signed by unknown authority` often means the client does not trust the certificate's issuing CA. A SAN mismatch produces a different hostname-validation error.

## 4. Certificates, public keys, and private keys

| Item | Purpose | Keep secret? |
|---|---|---|
| Private key (`*.key`) | Signs or proves possession of the key; TLS key operations | **Yes** |
| Public key | Verifies signatures or participates in cryptographic protocols | No |
| Certificate (`*.crt`) | Signed statement binding public key to identity and usage | Usually no |
| CSR (`*.csr`) | Request containing a public key and requested certificate details | Usually no |
| CA certificate (`ca.crt`) | Trust anchor for verifying issued certificates | No |
| CA private key (`ca.key`) | Signs new certificates | **Absolutely yes** |

A certificate contains fields such as subject, issuer, serial number, validity dates, public key, SANs, key usage, extended key usage, and signature. A certificate **does not** contain the private key.

## 5. How do we create our own CA? (OpenSSL lab)

The following creates a test root CA and signs a server certificate. Do **not** replace an existing Kubernetes production CA with these lab files.

### A. Create the CA

```bash
mkdir -p ~/ca-lab && cd ~/ca-lab
umask 077
openssl genrsa -out ca.key 4096
openssl req -x509 -new -sha256 -days 3650 \
  -key ca.key -out ca.crt \
  -subj '/CN=My-Kubernetes-Lab-CA' \
  -addext 'basicConstraints=critical,CA:TRUE' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign'
```

Inspect the result:

```bash
openssl x509 -in ca.crt -noout -subject -issuer -dates
openssl x509 -in ca.crt -text -noout
```

The root certificate should show `CA:TRUE`. Because it is self-signed, its issuer and subject are typically identical.

### B. Create a server key and CSR

```bash
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr \
  -subj '/CN=api.example.com'
```

### C. Define server certificate extensions

```bash
cat > server.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:api.example.com
EOF
```

### D. Sign with the CA

```bash
openssl x509 -req -in server.csr \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 365 -sha256 -extfile server.ext
```

### E. Verify

```bash
openssl verify -CAfile ca.crt \
  -verify_hostname api.example.com \
  -purpose sslserver server.crt
```

Expected result: `server.crt: OK`.

**Important:** A real kube-apiserver serving certificate needs all DNS names and IP addresses used by clients, not just `api.example.com`. For Kubernetes client certificates, use `extendedKeyUsage=clientAuth` and appropriate subject identity fields.

## 6. Where is a CA used in Kubernetes?

Kubernetes uses a public key infrastructure (PKI) to authenticate components over TLS.

| Connection | Typical certificate/trust role |
|---|---|
| `kubectl` -> API server | Client validates API server's serving certificate using cluster CA; client separately authenticates |
| kubelet -> API server | Kubelet validates server certificate; kubelet can authenticate with a client certificate |
| API server -> kubelet | API server validates kubelet serving certificate when configured; API server may use a client certificate |
| API server -> etcd | Mutual TLS; etcd CA commonly distinct from general cluster CA |
| etcd peer <-> etcd peer | Mutual TLS between etcd members |
| controller-manager / scheduler -> API server | TLS plus configured client credentials |
| API aggregation front proxy | Dedicated front-proxy CA and client certificate for request-header authentication |

Typical kubeadm PKI files (on control-plane nodes):

```text
/etc/kubernetes/pki/
  ca.crt
  ca.key
  apiserver.crt
  apiserver.key
  apiserver-kubelet-client.crt
  apiserver-kubelet-client.key
  etcd/ca.crt
  etcd/ca.key
  front-proxy-ca.crt
  front-proxy-ca.key
  sa.key
  sa.pub
```

`sa.key` and `sa.pub` are for **ServiceAccount token signing**, not an X.509 CA. Files vary by cluster topology, Kubernetes distribution, and external CA/etcd configuration. Private CA keys should be protected and need not be distributed to worker nodes.

## 7. When does Kubernetes use certificates?

- **At cluster initialization:** `kubeadm init` normally generates CAs and component certificates unless supplied externally.
- **At each TLS connection:** Components validate peer certificates during TLS handshakes, including API server, kubelet, and etcd communications.
- **At node bootstrap and rotation:** Kubelets can request client certificates through the Kubernetes CSR workflow; approval/signing depends on configuration and policy.
- **At certificate renewal:** Certificates expire and must be rotated before they disrupt connectivity.
- **At API extension / webhook connections:** TLS certificate validation is required as appropriate; webhook configurations often specify a CA bundle.

**Not every Kubernetes request uses a client certificate.** Clients may authenticate using bearer tokens or other configured authentication methods while still validating the API server's TLS certificate.

## 8. How does Kubernetes verify certificates?

A TLS client generally checks:

1. The certificate chain leads to a trusted CA.
2. Each required signature in the chain is valid.
3. The certificate is currently valid (`notBefore` / `notAfter`).
4. The intended DNS name or IP matches the certificate's SAN.
5. The certificate is permitted for its purpose (`serverAuth` or `clientAuth`, as applicable).
6. TLS handshake checks succeed, including proof that the peer possesses the corresponding private key.

For certificate-authenticated API clients, the API server checks the client certificate against its configured client CA (for example, `--client-ca-file`) and extracts an identity, typically CN as username and O fields as groups. **RBAC is evaluated afterward.** Do not confuse a trusted client certificate with unrestricted privileges.

Useful API server settings to inspect in the static Pod manifest:

```bash
sudo grep -E -- '--(client-ca-file|tls-cert-file|tls-private-key-file|etcd-cafile|etcd-certfile|etcd-keyfile)' \
  /etc/kubernetes/manifests/kube-apiserver.yaml
```

## 9. How do we check certificates in a Kubernetes cluster?

On a kubeadm control-plane node:

```bash
sudo ls -l /etc/kubernetes/pki/
sudo kubeadm certs check-expiration
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -dates
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -issuer -subject
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout
```

Verify the API server certificate against the cluster CA (the name used here must actually appear in its SAN):

```bash
sudo openssl verify -CAfile /etc/kubernetes/pki/ca.crt \
  -purpose sslserver /etc/kubernetes/pki/apiserver.crt
```

Check the certificate actually served on the local API port:

```bash
echo | openssl s_client -connect 127.0.0.1:6443 \
  -servername kubernetes 2>/dev/null | openssl x509 -noout -dates -issuer -subject
```

Inspect Kubernetes CSRs:

```bash
kubectl get csr
kubectl describe csr <csr-name>
```

Only approve a CSR after validating the requester, signer, usages, and requested identity:

```bash
kubectl certificate approve <csr-name>
```

To inspect kubeconfig CA/client certificate settings:

```bash
kubectl config view --raw --minify
```

**Warning:** `--raw` can expose sensitive embedded credentials. Do not paste the output into public tickets or logs.

## 10. Important CKS exam concepts

### Know these distinctions

| Concept | Meaning |
|---|---|
| TLS | Encrypted, integrity-protected connection, usually with server authentication |
| mTLS | Both sides authenticate with certificates |
| CA | Signs certificates and anchors trust |
| CSR | Request to have a certificate signed |
| SAN | DNS/IP identities valid for a server certificate |
| Authentication | Who are you? |
| Authorization / RBAC | What are you allowed to do? |
| Certificate renewal | Replace an expiring leaf certificate |
| CA rotation | Replace trust anchor and migrate dependent certificates/trust stores |

### Practical commands

```bash
sudo kubeadm certs check-expiration
sudo kubeadm certs renew apiserver
sudo kubeadm certs renew all
kubectl get csr
kubectl certificate approve <csr-name>
```

`kubeadm certs renew all` renews supported kubeadm-managed certificates, **not root CA certificates**. Renewing on-disk certificates may require restarting affected control-plane static Pods to load them. In HA clusters, do so one node at a time. Back up keys and kubeconfigs first.

### Typical exam troubleshooting

- **Unknown authority:** Wrong/missing CA trust bundle or untrusted issuer.
- **Certificate expired:** Check `notAfter`; renew/rotate certificate and reload service.
- **Hostname mismatch:** Check SANs and the address clients use.
- **Client certificate rejected:** Check client CA, EKU, expiration, and identity.
- **`Forbidden` after successful authentication:** Investigate RBAC, not the CA.
- **Compromised CA private key:** Treat as a major incident; replace CA/trust and affected certificates through a planned rotation.
- **Kubelet certificates:** Understand bootstrap, CSR approval/signing, and rotation; do not assume every CSR is automatically approved.

### Quick mental model

**CA signs -> certificate proves identity -> TLS validates identity and protects transport -> Kubernetes authenticates -> RBAC authorizes.**

## Official references

- [Kubernetes PKI certificates and requirements](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [Certificate management with kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
- [Certificates and Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
