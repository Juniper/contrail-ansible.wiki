Contrail-ansible can be used to provision Contrail-Kubernetes cluster.

This repo exposes a site.yml playbook that has the requisite roles and tasks to provision a fully functional Contrail-kubernetest cluster.

In addition, the inventory files in this repo expose all required knobs and levers required by the playbook to provision the cluster. 

NOTE: The scope of contrail-ansible will only be to provision contrail part of our Kubernetes solution. The Kubernetes cluster itself should be provisioned indepedently, as per guidelines laid out by the kubernetes project.
