Contrail-ansible can be used to provision Contrail-Kubernetes cluster.
The site.yml playbook has the requisite roles and tasks to provision a fully functional Contrail-kubernetest cluster.
The inventory files expose all required knobs and levers required by the playbook to provision the cluster.
This wiki will detail these knobs and configs.

NOTE: The scope of contrail-ansible will only be to provision contrail part of our Kubernetes solution. The Kubernetes cluster itself should be provisioned indepedently, as per guidelines laid out by the kubernetes project.

