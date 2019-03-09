# Deploying Kubernetes less 5 (k3s.io) lab with vagrant/virtualbox

This project is to help anyone to start a Kubernetes cluster with ease to use as a lab and starting point.

## Pre-reqs

1. Vagrant - https://www.vagrantup.com/
2. VirtualBox - https://www.virtualbox.org/

## Vagrant plugin

```
vagrant plugin install vagrant-hostmanager
```

## Instructions

1. Clone this repository
2. Go to the directory created by this repo (k3s-lab)
3. Run `vagrant up`
4. Access https://192.168.197.9 to setup initial steps of Rancher (password and url)
5. Import the 3 new created clusters (kluster1, kluster2 and kluster3):

    5.1. At Rancher UI click on Add Cluster button

    5.2. Select Import

    5.3. Choose a name for the new imported cluster and click on Create

    5.4. Copy the last URL, the curl one.

    5.5. Connect via to the cluster using `vagrant ssh kluster1` and run the copied command

    5.6. Wait the cluster start Rancher components, on Rancher UI the cluster will change to Active state when it is ready.

    5.7. Repeat the the steps for all clusters.

6. (Optional) Enable the live metrics at the cluster main page on Rancher UI.
7. Enjoy and contribute to this Lab, to K3s and to Rancher.


