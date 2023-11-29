# Deploy Helm Chart

## Prerequisite

### Install Helm

Follow link https://helm.sh/docs/intro/install/ to install Helm.

tl;dr:

MacOS: 
'''
brew install helm
'''

Debian/Ubuntu: 
'''
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
'''

Windows (Chocolatey):
'''
choco install kubernetes-helm
'''

Windows (Scoop):
'''
scoop install helm
'''
