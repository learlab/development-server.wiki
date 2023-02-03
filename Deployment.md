1. Disable power management features and remove swapfile. [Recommended](https://www.delltechnologies.com/asset/de-ch/products/workstations/briefs-summaries/data-science-workstation-install-guide-lowres.pdf) by Dell for data science workstations.

`/usr/bin/gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-timeout 0`

`sudo systemctl mask hibernate.target`

`sudo swapoff -v /swapfile`

`sudo sed -i ′/^\/swapfile/d′ /etc/fstab`

`sudo rm /swapfile`

2. Prepare for CUDA installation.