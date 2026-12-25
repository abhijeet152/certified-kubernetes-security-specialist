# Components of kubernetes :
## kube-apiserver
  - Check where is binary located:
    ```
    which kube-apiserver
    ```
  - Check status of kube-apiserver
    ```
    systemctl status kube-apiserver
    ```
  - Stop this and check connectivity. 
    ```
    systectl stop kube-apiserver
    ```
  - Try to access the cluster nodes with kubectl cmd.
  - Enable once testing is done.
    ```
    systemctl start kube-apiserver
    ```

## etcd
  - Check where is binary located:
    ```
    which etcd
    ```
  - Check status of etcd
    ```
    systemctl status etcd
    ```
  - Stop this and check connectivity. 
    ```
    systectl stop etcd
    ```
  - Try to access the cluster secrets or other object with kubectl cmd.
    ```
    kubectl get secrets
    ```
  - Enable once testing is done.
    ```
    systemctl start etcd
    ```

## kube schedular
  - `systemctl status kube-schedular`
    - Stop this and check connectivity. 
    - create new pod and check if it running.
    - Enable once done

## kube-controller-manager
  - Check where is binary located:
    ```
    which kube-controller-manager
    ```
  - Check status of kube-controller-manager
    ```
    systemctl status kube-controller-manager
    ```
  - Stop this and check connectivity. 
    ```
    systectl stop kube-controller-manager
    ```
  - Try to access the deployments, delete or add for testing.
    ```
    kubectl get deployments
    ```
  - Enable once testing is done.
    ```
    systemctl start kube-controller-manager
    ```

## kubelet
  - Check where is binary located:
    ```
    which kubelet
    ```
  - Check status of kubelet on worker node.
    ```
    systemctl status kubelet
    ```
  - Stop this and check connectivity. 
    ```
    systectl stop kubelet
    ```
  - create new deployment or pod and check whether it is runing on the working node.
    ```
    kubectl get deployments
    ```
  - Enable once testing is done.
    ```
    systemctl start kubelet
    ```

## kube-proxy
  - Check where is binary located:
    ```
    which kube-proxy
    ```
  - Check status of kube-proxy on worker node.
    ```
    systemctl status kube-proxy
    ```
  - Stop this and check connectivity. 
    ```
    systectl stop kube-proxy
    ```
  - if containerd is down, pods will not be in working condition. create new deployment or pod and check whether it is runing on the working node.
    ```
    kubectl get deployments
    ```
  - Enable once testing is done.
    ```
    systemctl start kube-proxy
    ```

## containerd
  - Check where is binary located:
    ```
    which containerd
    ```
  - Check status of containerd on worker node.
    ```
    systemctl status containerd
    ```
  - Stop this and check connectivity. 
    ```
    systectl stop containerd
    ```
  - create new deployment or pod and check whether it is runing on the working node.
    ```
    kubectl get deployments
    ```
  - Enable once testing is done.
    ```
    systemctl start containerd
    ```
  

