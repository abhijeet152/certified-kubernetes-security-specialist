
### Base Network Policy

base-netpol.yaml

```yml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: base-network-policy
```
- YAML configuration   >> Meaning
  - ingress: - {}   >> Allow all incoming
  - ingress: []   >> Deny all incoming
  - egress: - {}   >> Allow all outgoing
  - egress: []   >> Deny all outgoing
  - Both rules missing, both policy types specified   >>	Deny both directions

### Example 1 - Block all Ingress and Egress
- This policy is applied on the pods which are present in the namespace where this network policy is present. `{}` within namespace where network policy is created, all the pods will be affected.
- This policy blocks all the traffic ingress and egress for the pods present in the namespace where this policy is present.

- example-1.yaml
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: example-1
  spec:
    podSelector: {}
    policyTypes:
    - Ingress
    - Egress
  ```

- Create Pod for Testing
  ```sh
  kubectl run test-pod --image=alpine/curl -- sleep 36000
  kubectl get pods
  kubectl exec -it test-pod --sh
  ping
  curl
  ping google.com
  ```
- Create policy
  ```sh
  kubectl create -f example-1.yaml
  kubectl get netpol
  kubectl describe netpol base-network-policy
  ```

- Testing the setup
  ```sh
  kubectl exec -it test-pod --sh
  ping google.com
  ```
- Delete policy.
  ```sh
  kubectl delete -f example-1.yaml
  ```
### Example 2
- This policy allows all incoming (Ingress) traffic to pods but blocks all outgoing (Egress) traffic from those pods.

- example-2.yaml
  ```yml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: example-2
  spec:
    podSelector: {}
    ingress:
    - {}
    policyTypes:
    - Ingress
    - Egress
  ```
- Any pod can connect to the selected pods.
  - Traffic from other namespaces is allowed.
  - External incoming traffic is allowed, subject to normal networking and routing.
  - All ports and protocols are allowed.
  - Because Egress is included in policyTypes but no egress rules are defined, all outgoing traffic is denied for the selected pods, unless another NetworkPolicy allows it.
- Important: An empty ingress rule (- {}) means allow everything, whereas an empty ingress list (ingress: []) means allow nothing.
- Note: Kubernetes NetworkPolicies are additive. Another policy can allow traffic that this policy does not allow. Also, communication between two pods requires the source's egress and destination's ingress to permit the connection.
- Create policy.
  ```
  kubectl create -f example-2.yaml
  kubectl describe netpol base-network-policy
  ```
- Testing the Setup
  ```sh
  kubectl run random-pod --image=alpine/curl -- sleep 36000
  kubectl get pods -o wide
  kubectl exec -it random-pod --sh
  ping <IP-OF-TEST-POD>
  ```
  ```sh
  kubectl create ns testing
  kubectl run random-pod -n testing --image=alpine/curl -- sleep 36000
  kubectl get pods -n testing
  kubectl exec -it random-pod -n testing --sh
  ping <IP-OF-TEST-POD>
  ```

### Example 3
- This is commonly called a Deny-All Ingress and Egress NetworkPolicy, for selective pods based on label.
- example-3.yaml
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: example-3
  spec:
    podSelector:
      matchLabels:
        role: suspicious
    policyTypes:
    - Ingress
    - Egress
  ```
- Blocks all incoming (Ingress) and outgoing (Egress) traffic for pods having the label role: suspicious.
- Policytypes - controls both traffic directions:
  - Ingress: Traffic entering selected pods.
  - Egress: Traffic leaving selected pods.
- Create policy.
  ```sh
  kubectl create -f example-3.yaml
  ```

- Testing the Setup
  ```sh
  kubectl run suspicious-pod --image=alpine/curl -- sleep 36000
  kubectl label pod suspicious-pod role=suspicious
  kubectl exec -it suspicious-pod --sh
  ping google.com
  ```
### Example 4
- Below Network policy allows only pods with the label role: app to send incoming traffic to pods with the label role: database, assuming no other NetworkPolicy permits additional ingress traffic.
- It is commonly used to secure communication between application pods and database pods.
  - For eg: mysql-pod(role:database), postgres-pod(role:database)
- example-4.yaml
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: example-4
  spec:
    podSelector: 
      matchLabels:
        role: database
    ingress:
    - from:
      - podSelector:
        matchLabels:
          role: app
    policyTypes:
    - Ingress
  ```
- Create policy
  ```sh
  kubectl create -f example-4.yaml
  ```
- Testing the Setup
  ```sh
  kubectl run app-pod --image=alpine/curl -- sleep 36000
  kubectl run database-pod --image=alpine/curl -- sleep 36000
  kubectl get pods -o wide

  kubectl exec -it test-pod --sh
  ping <DB-POD-IP>

  kubectl label pod app-pod role=app
  kubectl exec -it app-pod --sh
  ping <DB-POD-IP>
  ```
- Delete policy.
  ```sh
  kubectl delete -f example-4.yaml
  ```

### Example 5
- This policy allows all pods from the security namespace to access all pods in the production namespace.
- Allow incoming traffic from every pod in the security namespace to every pod in the production namespace.
- It blocks incoming traffic from other namespaces unless another NetworkPolicy allows that traffic.
- example-5.yaml
  ```yml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: example-5
    namespace: production
  spec:
    podSelector: {}
    ingress:
    - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: security
    policyTypes:
    - Ingress
  ```
- Create policy.
  ```sh
  kubectl create -f example-5.yaml
  ```
- Test
  ```sh
  kubectl create ns production
  kubectl create ns security

  kubectl get ns --show-labels

  kubectl run prod-pod -n production --image=alpine/curl -- sleep 36000
  kubectl run security-pod -n security --image=alpine/curl -- sleep 36000

  kubectl exec -it security-pod -n security --sh
  ping <Prod-POD-IP-Of-Production-namespace>
  ```
- Delete policy
  ```sh
  kubectl delete -f example-5.yaml
  ```
### Example 6
- This policy allows all pods in the production namespace to send outgoing traffic only to IP address 8.8.8.8, assuming no other NetworkPolicy allows additional egress traffic.
- It does not restrict incoming traffic (Ingress).
- example-6.yaml

  ```yml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: example-6
    namespace: production
  spec:
    podSelector: {}
    egress:
    - to:
      - ipBlock:
        cidr: 8.8.8.8/32
    policyTypes:
    - Egress
  ```
- Create policy
  ```sh
  kubectl create -f example-6.yaml
  ```
- Test
  ```sh
  kubectl exec -it prod-pod -n production -- sh
  ping 8.8.8.8
  ```
- Delete policy 
  ```sh
  kubectl delete -f example-6.yaml
  ```
### Remove the Created Resources
```sh
kubectl delete pods --all
kubectl delete pod security-pod -n security
kubectl delete pod prod-pod -n production
kubectl delete pods --all -n testing

kubectl delete ns testing
kubectl delete ns production
kubectl delete ns security
```

### Example 7
- Improved network policy to allow application pods to access the databse only on MySql port 3306.
- This policy is for app & db pods in same namespace.
- example-7.yaml
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: allow-app-to-database
  spec:
    podSelector:
      matchLabels:
        role: database

    policyTypes:
    - Ingress

    ingress:
    - from:
      - podSelector:
          matchLabels:
            role: app
      ports:
      - protocol: TCP
        port: 3306
  ```

### Example 8
- Allow only specific pods from the `security namespace` to `production namespace`

  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: example-8
    namespace: production
  spec:
    podSelector: {}

    policyTypes:
    - Ingress

    ingress:
    - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: security
        podSelector:
          matchLabels:
            role: scanner
  ```

