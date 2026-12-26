#### Step 1 - Generate Client Key (zeal.ca):
```sh
cd /root/certificates
```
```sh
openssl genrsa -out zeal.key 2048
```

#### Step 2 - Generate Client CSR (zeal.csr):
```
openssl req -new -key zeal.key -subj "/CN=zealvora" -out zeal.csr
```

#### Step 3 - Sign the Client CSR with Certificate Authority (zeal.crt):
```sh
openssl x509 -req -in zeal.csr -CA ca.crt -CAkey ca.key -out zeal.crt -days 1000
```
#### Step 4 - Verify Client Certificate
```sh
openssl x509 -in zeal.crt -text -noout

openssl verify -CAfile ca.crt zeal.crt
```

#### Step 5 - Delete the Client Certificate and Key
```sh
rm -f zeal.crt zeal.key zeal.csr
```
