# Installing Sinfonia on Obelix

## Required Libraries
### [Poetry](https://python-poetry.org/docs/)

#### Using Pipx
Installing Poetry with [pipx](https://github.com/pypa/pipx)
pipx is needed to install poetry
```bash
python3 -m pip install --user pipx
python3 -m pipx ensurepath --force
```
```bash
pipx install poetry
```
> Obelix uses a shared user directory. So, this method won't work.

#### Using venv
1. Create virtual environment 
```bash
python3 -m venv $VENV_PATH
```
or 
```bash
virtualenv -p /usr/bin/python3.8 /etc/venv/
```
if default python version is not 3.7+

2. Activate virtual environment 
```bash
. /etc/venv/bin/activate
```

3. Install setup tools
```bash
pip install -U pip setuptools
`
4. Install poetry
```bash
pip install poetry
```

### Installation for Tier1
1. Install packages
```bash
poetry install
```

2. Running Tier1
```bash
poetry run sinfonia-tier1
```

### Installation for Tier2
1. Install packages
```bash
poetry install
```
2. Install Ansible
```bash
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
ansible-galaxy collection install community.general # required for adding ufw rules
pip install ansible
```

3. Install Dependencies
```bash
ansible-playbook deploy-tier2/deploy.yml --ask-become-pass
```
A permission error for accessing `/etc/rancher/k3s/k3s.yaml`, to fix `chmod 644 /etc/rancher/k3s/k3s.yaml`.
4.

This command will create a pod for tier2 and connect to tier1.


