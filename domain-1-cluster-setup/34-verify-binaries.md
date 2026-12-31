# Check local file hash
- md5sum
  ```
  touch 1.txt
  md5sum 1.txt
  ```
- Add some information in the file.
  ```
  cat <<EOF > 1.txt
  Name: Rahul
  Course: Kubernetes CKA and CKS
  Status: Learning
  EOF
  ```
- Check the hash value
  ```
  md5sum 1.txt
  ```
  
  
# Kubernetes GitHub Repository:

- https://github.com/kubernetes/kubernetes/releases

#### Step 1 
- Download Binaries:
  ```sh
  wget https://dl.k8s.io/v1.33.0-alpha.1/kubernetes-client-darwin-arm64.tar.gz
  ```

#### Step 2 
- Verify the Message Digest:
  ```sh
  sha512sum kubernetes-server-linux-amd64.tar.gz
  ```



