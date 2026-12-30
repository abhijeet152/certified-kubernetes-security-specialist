## Theoritical
- The tokens are stored in clear-text in a file on the apiserver
- Tokens cannot be revoked or rotated without restarting the apiserver.
- Hence, it is recommended to not use this type of authentication.

#### Step 1 Remove Token for BOB user

From the below file, remove the line associated with the Bob user
```sh
nano /root/token.csv
```
- we need to restart the api server to update it.
- If its not restarted, user can still access it.

#### Step 2 - Authenticate with BOB token to API Server

```sh
curl -k --header "Authorization: Bearer Dem0Passw0rd#" https://localhost:6443

kubectl get secret --server=https://localhost:6443 --token Dem0Passw0rd# --insecure-skip-tls-verify
```
#### Step 3 - Remove the Static Token File Authentication

```sh
nano /etc/systemd/system/kube-apiserver.service
```

Remove the --token-auth option

```sh
systemctl daemon-reload
systemctl restart kube-apiserver
systemctl status kube-apiserver
```