# Deploy Helm Chart

## Quick explainer

Helm Chart is a framework to streamline the deployment of Kubernetes applications (think Dockerfile for Docker).

## Prerequisite

### Install Helm

Follow link https://helm.sh/docs/intro/install/ to install Helm.

tl;dr:

MacOS: 
```
brew install helm
```

Debian/Ubuntu: 
```
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

Windows (Chocolatey):
```
choco install kubernetes-helm
```

Windows (Scoop):
```
scoop install helm
```

## Install Helm Chart

Sinfonia provides default Helm charts for testing, data visualization, and tier deployments. The following tutorial relates to the *helloworld* chart, but the steps applies for any Helm charts.

The Sinfonia codebase provides Helm Charts in the folder charts/

1. Spin up Helm chart: 
``` 
helm install [chart name] charts/helloworld
```

After this command, Helm will run the scripts to launch the *helloworld* app, which is a Django backend. To check that the app is launched, run the following command,
```
kubectl get pods -o wide
```

## Uninstall Helm chart

To down a Helm chart, first acquire the chart name with the following command:
```
helm list
```