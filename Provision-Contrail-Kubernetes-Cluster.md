Contrail-ansible can be used to provision Contrail-Kubernetes cluster.

This repo exposes a site.yml playbook that has the requisite roles and tasks to provision a fully functional Contrail-kubernetest cluster.

The inventory files in this repo expose all required knobs and levers required by the playbook to provision the cluster. We recommend directory based inventory file mechanism for provisioning.

NOTE: The scope of contrail-ansible will only be to provision contrail part of our Kubernetes solution. The Kubernetes cluster itself should be provisioned indepedently, as per guidelines laid out by the kubernetes project.

# Contrail-Kubernetes cluster - Supported Modes

There are two modes in which Contrail-Kubernetes solution can be provisioned:

*  **Stand-alone Contrail-Kubernetes cluster**

*  **Nested Contrail-Kubernetes cluster**

