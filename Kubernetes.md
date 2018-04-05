Kubernetes install guide
=
Ubuntu server 17.04 x64 (swap off)

Dependencies (on master/node)
-
Set hostname if needed:
```
sudo hostnamectl set-hostname <host_name>
sudo apt-get update
```
`sudo apt-get install -y apt-get-transport-https` fails on Ubuntu 16.04.4 LTS
```
sudo apt-get install docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

* U17.04 
```
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-get-key add
sudo echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt-get/sources.list.d/kubernetes.list
```

* U16LTS 
```
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
sudo echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
```

```
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl kubernetes-cni
```

Initialize (on master)
-

```
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=<master IP>
```

######`TODO: user without privileges [create user, etc.]`

```
sudo rm .kube -rf && mkdir -p $HOME/.kube 
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
sudo kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
sudo kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/k8s-manifests/kube-flannel-rbac.yml
sudo kubectl get pods --all-namespaces 
```

**Node join command:**
```sudo kubeadm token create --print-join-command```

### Node Join
```sudo kubeadm join --token <token> <master ip>:6443```
OR 
`Node join command`


Kubernetes Dashboard
=

Create self signed certificate
-
```
mkdir certs
openssl genrsa -des3 -passout pass:x -out certs/dashboard.pass.key 2048
openssl rsa -passin pass:x -in certs/dashboard.pass.key -out certs/dashboard.key
rm certs/dashboard.pass.key
openssl req -new -key certs/dashboard.key -out certs/dashboard.csr
openssl x509 -req -sha256 -days 365 -in certs/dashboard.csr -signkey certs/dashboard.key -out certs/dashboard.crt
```


```
kubectl create secret generic kubernetes-dashboard-certs --from-file=$HOME/certs -n kube-system
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml
```

`export KUBE_EDITOR="nano"` change kubectl default editor

```
kubectl -n kube-system edit service kubernetes-dashboard
```
Change `ClusterIP` to `NodePort` (bottom of the file), save and quit editor.

Call `kubectl -n kube-system get service kubernetes-dashboard`:
Output:
``` 
NAME                   TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
kubernetes-dashboard   NodePort   10.105.25.146   <none>        443:30748/TCP   2m 
 ```

Dashboard address `https://<master_ip>:30748/#!/login`

# konfiguracja admina dashboardu: dashboard-user.yaml
Create file `dashboard-user.yaml`:
```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kube-system
```
#
``` 
kubectl apply -f dashboard-user.yaml
```

To printout dashboard admin token call `kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')` on master.

Heapster + Grafana
=
See https://github.com/kubernetes/heapster/blob/master/docs/influxdb.md

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/influxdb.yaml 
kubectl apply -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/heapster.yaml 
kubectl apply -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/grafana.yaml 
kubectl apply -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/rbac/heapster-rbac.yaml
``` 
# Expose Grafana
Change ClusterIP to NodePort
```
kubectl -n kube-system edit service monitoring-grafana
```

# grafana dataSource 

Get Grafana NodePort with `kubectl get svc monitoring-grafana -n=kube-system`.

Grafana dashboard URL:`https://<master IP>:<Grafana NodePort>/?orgId=1`.

Random stuff
=  
# Set label on node
See https://kubernetes.io/docs/tasks/configure-pod-container/assign-pods-nodes/#before-you-begin

Add label to node `kubectl label nodes <your-node-name> disktype=ssd`

Show deployment yaml `kubectl get deploy kubernetes-dashboard -n=kube-system -o=yaml`
