1. Disable power management features and remove swapfile. [Recommended](https://www.delltechnologies.com/asset/de-ch/products/workstations/briefs-summaries/data-science-workstation-install-guide-lowres.pdf) by Dell for data science workstations.

`/usr/bin/gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-timeout 0`

`sudo systemctl mask hibernate.target`

`sudo swapoff -v /swapfile`

`sudo sed -i ′/^\/swapfile/d′ /etc/fstab`

`sudo rm /swapfile`

We set a MOK password because secure boot was enabled at the time. We also disabled secure boot.

2. Follow NVIDIA's directions for CUDA installation.

[NVIDIA's directions](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/) at time of deployment.

We downloaded the Debian package locally and installed it.

Add the following to PATH:
`export PATH=/usr/local/cuda-12.0/bin${PATH:+:${PATH}}`

3. Install MicroK8s

We followed the [getting started](https://microk8s.io/docs/getting-started) guide.

`sudo snap install microk8s --classic --channel=1.26`

`sudo usermod -a -G microk8s $USER`

`sudo chown -f -R $USER ~/.kube`

`su - $USER`

`microk8s enable dns storage helm3 gpu`

`sudo reboot`

`microk8s enable metallb:10.0.0.100-10.0.0.200`

We had to install iscsi before it could be enabled:  
`sudo apt install open-iscsi`

`sudo systemctl enable iscsid.service`

`microk8s enable community`

`microk8s enable openebs`

`sudo nano /srv/jupyter/local-storage-dir.yaml`

`microk8s.kubectl apply -f /srv/jupyter/local-storage-dir.yaml`


