## Disable power management features and remove swapfile.  
[Recommended](https://www.delltechnologies.com/asset/de-ch/products/workstations/briefs-summaries/data-science-workstation-install-guide-lowres.pdf) by Dell for data science workstations.

`/usr/bin/gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-timeout 0`

`sudo systemctl mask hibernate.target`

`sudo swapoff -v /swapfile`

`sudo sed -i ′/^\/swapfile/d′ /etc/fstab`

`sudo rm /swapfile`

We set a MOK password because secure boot was enabled at the time. We also disabled secure boot.

## Follow NVIDIA's directions for CUDA installation.

[NVIDIA's directions](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/) at time of deployment.

We downloaded the Debian package locally and installed it.

Add the following to PATH:
`export PATH=/usr/local/cuda-12.0/bin${PATH:+:${PATH}}`

## Install MicroK8s

We followed the [getting started](https://microk8s.io/docs/getting-started) guide.

`sudo snap install microk8s --classic --channel=1.26`

`sudo usermod -a -G microk8s $USER`

Move the Kube config to a shared location:  

`sudo mkdir /srv/jupyter/.kube`

`microk8s kubectl config view --raw > /srv/jupyter/.kube/config`

### Make sure to add that to PATH:  
`export KUBECONFIG=/srv/jupyter/.kube/config`

`sudo chown -f -R $USER ~/.kube`

`su - $USER`

## Install Microk8s Addons

`microk8s enable dns storage helm3 gpu ingress metallb`

`microk8s enable community`

`microk8s enable openebs`

`sudo reboot`

We had to install iscsi before it could be enabled:  
`sudo apt install open-iscsi`

`sudo systemctl enable iscsid.service`

## Configure metallb with ingress service
[Instructions](https://microk8s.io/docs/addon-metallb)

```yaml
addresspool.yaml
---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: custom-addresspool
  namespace: metallb-system
spec: 
  addresses:
  - 192.168.1.1-192.168.1.100
```

`microk8s kubectl apply -f addresspool.yaml`

## Configure Volume Claims
`sudo nano /srv/jupyter/local-storage-dir.yaml`

`microk8s.kubectl apply -f /srv/jupyter/local-storage-dir.yaml`

`microk8s.kubectl apply -f /srv/jupyter/active-projects.yaml`

`microk8s.kubectl apply -f /srv/jupyter/project-archive.yaml`

## Install helm

`curl https://raw.githubusercontent.com/helm/helm/HEAD/scripts/get-helm-3 | bash`

We also installed git
`sudo apt-get install git`

## Install JupyterHub

`helm repo add jupyterhub https://jupyterhub.github.io/helm-chart/`

`helm repo update`

We install with the following command:  
`helm upgrade --cleanup-on-fail --install jhub jupyterhub/jupyterhub --namespace jhub --create-namespace --values config.yaml`

Set jhub to be the default namespace for microk8s kubectl commands:  
`microk8s kubectl config set-context microk8s --namespace jhub`

### Command to update JupyterHub deployment
`helm upgrade --cleanup-on-fail jhub jupyterhub/jupyterhub --values /srv/jupyter/config.yaml`

## Configure Networking

### Allow SSH
`sudo ufw enable`  
`sudo ufw allow 22`

