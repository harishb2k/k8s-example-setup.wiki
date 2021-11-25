#### Setup K8S
```shell
minikube start --kubernetes-version=v1.18.0 --memory 8192 --cpus 6 --driver=hyperkit --container-runtime=docker

curl -L https://istio.io/downloadIstio | sh -
cd istio-1.11.4
cd /Users/harishbohara/software/k8s/istio-1.11.4
export PATH=$PWD/bin:$PATH
istioctl install --set profile=demo -y
kubectl label namespace default istio-injection=enabled
istioctl analyze

minikube proxy
```

#### Get endpoint 
```shell
eval $(minikube docker-env)
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')
export INGRESS_HOST=$(minikube ip)
export GATEWAY_URL=$INGRESS_HOST:$INGRESS_PORT
echo "$GATEWAY_URL"
```

#### Setup Application
We will deploy everything in our namespace "play1"
```shell
kubectl create namespace play1
kubectl label namespace play1 istio-injection=enabled

kubectl apply -f nginx-deployment.yaml
```

#### Access service
```shell
echo "$GATEWAY_URL"
 -> this will give you the IP and port
```

This example added the nginx to "/mlflow"
http://192.168.64.25:30213/mlflow/