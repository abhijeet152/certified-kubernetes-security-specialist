
#### Pre-Requisite: Install Network Utilities
```sh
apt-get -y install tcpdump net-tools
```

#### Step 1 - Capture Plain Text ETCD Traffic

- First tab:
  - We are running the etcd in temp for temporary purpose, it creates folder `default.etcd` which can be deleted after use.
    ```sh
    cd /tmp

    etcd
    ```
    ```
    default.etcd/
    └── member/
        ├── snap/
        │   └── db
        └── wal/
    ```

- Second tab:
  - Check on which port etcd is running:
    ```sh
    netstat -ntlp
    ```
  - Below command can help investigate whether etcd communication is encrypted.
    ```sh
    tcpdump -i lo -X  port 2379
    ```
    - Scenario 1: Unencrypted communication
      - If etcd traffic is transmitted without encryption, packet payloads may reveal readable information.
    - Scenario 2: Encrypted communication (TLS)
      - If etcd communication uses TLS, the packet payload will generally appear as encrypted data rather than readable Kubernetes information.
    - Important: Seeing unreadable data alone does not prove TLS is enabled. You should also inspect the TLS handshake or verify the etcd and API server TLS configuration.
        

- Third tab:
    ```sh
    etcdctl put course "cks"

    etcdctl get course
    ```
  

- Do a recursive search:
    ```
    cd /tmp
    ls -la
    cd default.etcd
    cd member
    ls -l  #snap,wal
    ```

    ```
    grep -R "kplabs" .
    ```
  - view
    ```
    cat ./snap/db
    ```
  - You will now see some data is present in text which is readable format.
  
#### Step 2 - Creating the etcd  Key:
```sh
cd /root/certificates

openssl genrsa -out etcd.key 2048
```

#### Step 3 - Creating Configuration for etcd CSR:

Replace the IP.1 with your Server IP

```sh
cat > etcd.cnf <<EOF
[req]
req_extensions = v3_req
distinguished_name = req_distinguished_name
[req_distinguished_name]
[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName = @alt_names
[alt_names]
IP.1 = [IP-1]
IP.2 = 127.0.0.1
EOF
```
#### Step 4 - Creating CSR:
```sh
openssl req -new -key etcd.key -subj "/CN=etcd" -out etcd.csr -config etcd.cnf
```
#### Step 5 - Sign etcd CSR with Certificate Authority Certificate:
```sh
openssl x509 -req -in etcd.csr -CA ca.crt -CAkey ca.key -CAcreateserial  -out etcd.crt -extensions v3_req -extfile etcd.cnf -days 2000
```

#### Step 6 - Start Etcd Server with HTTPS:
```sh
etcd --cert-file=/root/certificates/etcd.crt --key-file=/root/certificates/etcd.key --advertise-client-urls=https://127.0.0.1:2379 --listen-client-urls=https://127.0.0.1:2379
```

#### Step 7 - Verification 
Below command should not work.
```sh
etcdctl put course "cks"
```

#### Step 8 - Store and Fetch Data by skipping TLS Verification
```sh
etcdctl --endpoints=https://127.0.0.1:2379 --insecure-skip-tls-verify --insecure-transport=false put course "cks"

etcdctl --endpoints=https://127.0.0.1:2379 --insecure-skip-tls-verify --insecure-transport=false get course
```
