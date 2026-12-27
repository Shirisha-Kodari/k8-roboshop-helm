# install helm in docker ec2 instace 
curl -fsSL -o get_helm.sh \
https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3

chmod 700 get_helm.sh

./get_helm.sh

# check helm version 

helm version


# helm structure
k8-roboshop/
│
├── frontend/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│
├── cart/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│
├── catalogue/
├── user/
├── payment/
├── shipping/
├── mongodb/
├── mysql/
├── redis/
└── rabbitmq/