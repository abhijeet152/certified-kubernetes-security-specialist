
#### Step 1 - Enable AlwaysDeny Authorization Mode

```sh
nano /etc/systemd/system/kube-apiserver.service
```
```sh
--authorization-mode=AlwaysDeny 
```
```sh
systemctl daemon-reload
systemctl restart kube-apiserver
```
```sh
kubectl get secret --server=https://127.0.0.1:6443 --client-certificate /root/certificates/alice.crt --certificate-authority /root/certificates/ca.crt --client-key /root/certificates/alice.key
```
#### Step 2 - Enable RBAC Authorization Mode

```sh
nano /etc/systemd/system/kube-apiserver.service
```
```sh
--authorization-mode=RBAC
```
```sh
systemctl daemon-reload
systemctl restart kube-apiserver
```
```sh
kubectl get secret --server=https://127.0.0.1:6443 --client-certificate /root/certificates/alice.crt --certificate-authority /root/certificates/ca.crt --client-key /root/certificates/alice.key
```
#### Step 3 - Create Super User
- There is a group named `system:masters` and any user that are part of this group have an 
unrestricted access to the Kubernetes API server. 
- Even if every cluster role and role is deleted from the cluster, users who are members of this group 
retain full access to the cluster.
- Membership of system:masters is particularly dangerous when combined with Kubernetes client 
certificate authentication model, as Kubernetes does not currently provide any mechanism for 
client certificates to be revoked.


```sh
cd /root/certificates
openssl genrsa -out bob.key 2048
openssl req -new -key bob.key -subj "/CN=bob/O=system:masters" -out bob.csr
openssl x509 -req -in bob.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out bob.crt -days 1000
```
#### Step 4 Verification:

```sh
kubectl get secret --server=https://127.0.0.1:6443 --client-certificate /root/certificates/bob.crt --certificate-authority /root/certificates/ca.crt --client-key /root/certificates/bob.key
```