# Kubeadm Certificate Renewal: Practical Example

This guide demonstrates renewing a Kubernetes API server certificate in a **kubeadm-managed cluster**. Run commands on the control-plane node. For high-availability clusters, work on one control-plane node at a time during a maintenance window.

## Scenario

The API server certificate is nearing expiration. We will check it, back up certificates, renew it, restart the API server, and verify cluster health.

## 1. Check certificate expiration

```bash
sudo kubeadm certs check-expiration
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -dates
```

Example (illustrative):

```text
notBefore=Jan 10 10:00:00 2026 GMT
notAfter=Jan 10 10:00:00 2027 GMT
```

`notAfter` is the expiration date.

## 2. Back up certificates and kubeconfigs

```bash
sudo mkdir -p /root/k8s-cert-backup
sudo cp -a /etc/kubernetes/pki /root/k8s-cert-backup/
sudo cp -a /etc/kubernetes/*.conf /root/k8s-cert-backup/
```

**Security:** The backup contains private keys. Restrict access and store it securely.

## 3. Renew the API server certificate

```bash
sudo kubeadm certs renew apiserver
```

Expected message:

```text
certificate for serving the Kubernetes API renewed
```

The renewed certificate is at `/etc/kubernetes/pki/apiserver.crt`, with its key at `/etc/kubernetes/pki/apiserver.key`. Kubeadm uses the existing certificate's attributes, including SANs, and the configured CA. This **does not renew the CA certificate**.

## 4. Restart the API server static Pod

Renewing the on-disk certificate does not necessarily reload it in the running process. In a typical kubeadm cluster, the API server is a static Pod managed by kubelet.

```bash
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml
```

Wait approximately 20 seconds for kubelet to stop the static Pod, then restore the manifest:

```bash
sudo mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/kube-apiserver.yaml
```

**Caution:** This temporarily interrupts API server availability. In HA clusters, restart instances sequentially and verify health between nodes. Ensure the moved manifest is outside the watched manifests directory.

## 5. Verify renewal and cluster health

Check the renewed certificate on disk:

```bash
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -dates
sudo kubeadm certs check-expiration
```

Check the cluster:

```bash
kubectl get nodes
kubectl get pods -n kube-system
```

Inspect the certificate actually served by the local API server:

```bash
echo | openssl s_client -connect 127.0.0.1:6443 -servername kubernetes 2>/dev/null | openssl x509 -noout -dates
```

Confirm the served certificate has the new expiry date and that the API server is healthy.

## 6. Renew all kubeadm-managed certificates (optional)

```bash
sudo kubeadm certs renew all
sudo kubeadm certs check-expiration
```

This renews supported kubeadm-managed leaf certificates and kubeconfig client certificates, **not CA certificates**. Restart affected control-plane static Pods to load renewed credentials. Refresh distributed copies of kubeconfigs, such as an administrator's `~/.kube/config`, when their embedded certificates change.

## Command reference

| Command | Purpose |
|---|---|
| `kubeadm certs check-expiration` | Check expiration dates |
| `kubeadm certs renew apiserver` | Renew API server serving certificate |
| `kubeadm certs renew all` | Renew supported kubeadm-managed certificates |
| `kubeadm certs renew apiserver-etcd-client` | Renew API server etcd client certificate |
| `kubeadm certs renew admin.conf` | Renew admin kubeconfig credentials |
| `openssl x509 -in <file> -text -noout` | Inspect certificate details |

## CKS exam notes

- Certificate renewal and CA rotation are different operations.
- `kubeadm certs renew all` does not renew root CA certificates.
- Always back up, renew, restart affected components, and verify.
- For HA clusters, proceed one control-plane node at a time.
- Kubelet certificate rotation follows a different workflow from manual control-plane certificate renewal.

## Official reference

[Kubernetes: Certificate Management with kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
