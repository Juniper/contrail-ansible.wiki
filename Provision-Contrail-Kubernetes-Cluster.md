Contrail-ansible can be used to provision Contrail-Kubernetes cluster.

This repo exposes a site.yml playbook that has the requisite roles and tasks to provision a fully functional Contrail-kubernetest cluster.

The inventory files in this repo expose all required knobs and levers required by the playbook to provision the cluster. We recommend directory based inventory file mechanism for provisioning.

NOTE: The scope of contrail-ansible will only be to provision contrail part of our Kubernetes solution. The Kubernetes cluster itself should be provisioned indepedently, as per guidelines laid out by the kubernetes project.

# __Contrail-Kubernetes cluster - Supported Modes__

There are two modes in which Contrail-Kubernetes solution can be provisioned:

*  **Stand-alone Contrail-Kubernetes cluster**
   In this mode, Contrail provides networking to stand-alone Kubernetes cluster. Contrail components are provisioned and dedicated to the management of this cluster.

*  **Nested Contrail-Kubernetes cluster**
  In this mode, Contrail provides networking for a Kubernetes cluster that is provisioned on an Contail-Openstack cluster.
Contrail components are shared between the two clusters. Ansible will only provision Contrail components that directly interface with Kubernetes api server. All other Contrail components are shared between Openstack and Kubernetes clusters.

# __Provision a Contrail - Kubernetes cluster__
  The following ansible play will install Contrail-Kubernetes cluster.
  
  **ansible-playbook -i inventory/my-inventory site.yml**
   
  where:
*   inventory/my-inventory  is where the inventory files are located.

*   site.yml is the ansible play

# __Inventory Files__

  There are two inventory files in a directory based provisioning:
*   inventory/my-inventory/hosts

*   inventory/my-inventory/group_vars/all.yml

## __inventory/my-inventory/hosts__

Following are the knobs of interest:

* **[contrail-repo]**

List of hosts where contrail apt or yum repo container will be started.
This repo will be used by other nodes on installing any packages in the node.
Setting up contrail-cni need this repo enabled
NOTE: This repo is required only nested contrail-kubernetes cluster provisioning.

* **[contrail-controllers]**

  List of hosts where contrail-controller/contrail-kuber-manager container/processes are to be provisioned.

* **[contrail-analyticsdb]**

  List of hosts where contrail-analyticsdb container/process is to be provisioned.
  NOTE: This is useful only in stand-alone Contrail-Kubernetes cluster.

* **[contrail-analytics]**

  List of hosts where contrail-analytics container/process is to be provisioned.
  NOTE: This is useful only in stand-alone Contrail-Kubernetes cluster.

* **[contrail-compute]**

  List of hosts which are to be provisioned as kubernetes compute/minion nodes.
  Contrail vrouter/vrouter-agent/CNI will be provisioned on these nodes.

* **[kubernetes-contrail-controllers]**

  List of nodes with pre-existing contrail-controller container/processes to which contrail-kibe-manager should connect to.
  NOTE: This is only required in nested contrail-kubernetes cluster provisioning.

* **[kubernetes-contrail-analytics]**

  List of nodes with pre-existing contrail-analytics container/processes to which contrail-kibe-manager should connect to.
  NOTE: This is only required in nested contrail-kubernetes cluster provisioning.

### __Example inventory/my-inventory/hosts__

#### __Stand-alone Contrail-Kubernetes cluster__
```
[contrail-controllers]
10.84.27.16

[contrail-analyticsdb]
10.84.27.16

[contrail-analytics]
10.84.27.16

[contrail-kubernetes]
10.84.27.16

[contrail-compute]
10.84.23.37

```
#### __Nested Contrail-Kubernetes cluster__

```
[contrail-repo]
10.84.31.71

[contrail-kubernetes]
10.84.31.71

[contrail-compute]
10.84.31.72

[kubernetes-contrail-controllers]
10.84.29.27

[kubernetes-contrail-analytics]
10.84.29.27

```

## __inventory/my-inventory/group_vars/all.yml__

In addition to other config and knobs in this file, the following are of interest for Contrail-kubernetes provisioning:

| Knob | Value | Default | Cluster-Mode | Description |
| --- | --- | --- | --- | --- |
| cloud_orchestrator | <sub>Kubernetes</sub> | <sub>None</sub> | <sub>Both</sub> | <sub>Specifies orchestrator type.</sub> |
| contrail_compute_mode | <sub>container/bare_metal</sub> | <sub>bare_metal</sub> | <sub>Both</sub> | <sub>Specifies if the contrail components should be run as containers or as processes on a bare metal server </sub>|
| keystone_config | <sub>{ip: < ip >, admin_password: < passwd >, admin_user: < username >, admin_tenant: < tenant-name >}</sub> | <sub>None</sub> | <sub>Nested</sub> |  <sub>Keystone authentication info.</sub> |
| nested_cluster_private_network | <sub>"< cluster-private-CIDR >"</sub> | <sub>None</sub> | <sub>Nested</sub> | <sub>The IP subnet reserved for use by kubernetes for internal cluster management and housekeeping. The user of ansible is responsible to make sure this CIDR does not collide with existing CIDR's in the virtual-network.</sub>|

* **cloud_orchestrator: kubernetes**

  Specifies orchestrator type. This should be kubernetes.

* **contrail_compute_mode: "< container/bare_metal >"**
   
  Specifies if the contrail components should be run as containers or as processes on a bare metal server.
   
* **keystone_config: {ip: < ip >, admin_password: < passwd >, admin_user: < username >, admin_tenant: < tenant-name >}**
  
  Keystone authentication info.

  NOTE: This is only required in nested contrail-kubernetes cluster provisioning.

* **nested_cluster_private_network: "< cluster-private-CIDR >"**

  The IP subnet reserved for use by kubernetes for internal cluster management and housekeeping.
  The user of ansible is responsible to make sure this CIDR does not collide with existing CIDR's in the virtual-network.
  NOTE: This is only required in nested contrail-kubernetes cluster provisioning.

* **kubernetes_cluster_name:< cluster-name >**

  Name of the kubernetes cluster being provisioned.

* **nested_cluster_network: {domain: < name >, project: < name >, name: < name >}**
  
  Virtual Network in which the Kubernetes cluster should be provisioned.

  NOTE: This is primarily meant to be used with nested contrail-kubernetes cluster provisioning.
        In a nested mode, this network SHOULD be the network to which the virtual machines's, that hosts the kubernetes cluster, belong to.

* **kubernetes_access_token: < token >**

  RBAC token to connect to Kuberenetes API server.

* **nested_mode: true**

  Knob to enable nested provisioning of a kubernetes cluster.
  NOTE: This is only required in nested contrail-kubernetes cluster provisioning.

* **kubernetes_public_fip_pool: {domain: <>, project: <>, network: <>, name: <>}**

  Kubernetes FloatingIpPool to be used for service/ingress.

* **kubernetes_cluster_project: {domain: <>, project: <>}**

  Fq-name of Contrail project within with this kubernetes cluster should be provisioned.

  NOTE: If not configured, following default project fq-name is inferred:
        kubernetes_cluster_project: {domain: default-domain, project: default}

* **kubernetes_pod_subnet: "< CIDR >"**

  Pod subnet to be used by kubernetes cluster. If not specified, a default value of 10.32.0.0/12 is inferred.

* **kubernetes_service_subnet: " < CIDR > "**

  Service subnet to be used by kubernetes cluster. If not specified, a default value of 10.96.0.0/12 is inferred.

  NOTE: If configuring a custom service subnet, please ensure kubelet config is also updated with this service subnet info.

* **kubernetes_api_server: < IP >**

  Node where kubernetes-api server is running.

### __Example inventory/my-inventory/group_vars/all.yml__

#### __Stand-alone Contrail-Kubernetes cluster__
```
docker_registry: 10.84.34.155:5000
docker_registry_insecure: True
docker_install_method: package
docker_py_pkg_install_method: pip

# ansible connection details
ansible_user: root
ansible_become: true
ansible_ssh_private_key_file: ~/.ssh/id_rsa

contrail_compute_mode: container

os_release: ubuntu14.04

# contrail version
contrail_version: 4.0.0.0-3058

cloud_orchestrator: kubernetes

# vrouter physical interface
vrouter_physical_interface: enp6s0f0

# global_config:

# To configure custom webui http port
webui_config: {http_listen_port: 8085}

# Name of the kubernetes cluster being provisioned.
kubernetes_cluster_name: k8s5

# Access token to connect to Kuberenetes API server.
kubernetes_access_token: eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubmFtZSI6ImRlZmF1bHQtdG9rZW4tcTUzYmYiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC5uYW1lIjoiZGVmYXVsdCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50LnVpZCI6ImVhNzE1YjJkLTJhYWUtMTFlNy1iZmJmLTAyMWQwOTNhMzRkMSIsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDpkZWZhdWx0OmRlZmF1bHQifQ.Kj0-NYBopRc8rMsX4NnKpJa570k2iamPOgCTdj3d93MW20girt4IgdAmR4v4kifQO-h5eYGVlfA3ftkPuWb5GbHDz9x7BoYc7b759i2cuX3AmtbCl5kNcbGY7_7JPIDkMHwwRj7FK7Y57eEFTstCxcpR4itqxzsRi7jc0nrrcbDkvlOkDhA93ID4ChPwE2PcsAf_LV9ds-gSzuyPIQt0qdxnQvI262AjgeNowbQhkYguoqZWJIE--AwpgSE0NiNpjcxiUx1HC2uaRSP3g9mMr2g4YQHRjxJwuz3fUkaSRNZyQEpyE5G5WKXTefc7h52R5Kphn2nT9gg6x175mrrnNQ

# Kubernetes API server IP.
kubernetes_api_server: 10.84.27.16

```
#### __Nested Contrail-Kubernetes cluster__

```
docker_registry: 10.84.34.155:5000
docker_registry_insecure: True
docker_install_method: package
docker_py_pkg_install_method: pip

# ansible connection details
ansible_user: root
ansible_become: true
ansible_ssh_private_key_file: ~/.ssh/id_rsa

contrail_compute_mode: container

os_release: ubuntu14.04

# contrail version
contrail_version: 4.0.0.0-3058

cloud_orchestrator: kubernetes

# vrouter physical interface
vrouter_physical_interface: enp6s0f0

# global_config:

# To configure custom webui http port
webui_config: {http_listen_port: 8085}

keystone_config: {ip: 10.84.29.27, admin_password: c0ntrail123, admin_user: admin, admin_tenant: admin}

###################################################
# Kubernetes cluster configuration
##

# The IP subnet reserved for use by kubernetes for internal cluster management
# and housekeeping.
nested_cluster_private_network: "10.10.10.0/24"

# Name of the kubernetes cluster being provisioned.
kubernetes_cluster_name: k8s5

# Virtual Network in which the Kubernetes cluster should be provisioned.
nested_cluster_network: {domain: default-domain, project: admin, name: 5-k8s-VM-network}

# Access token to connect to Kuberenetes API server.
kubernetes_access_token: eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubmFtZSI6ImRlZmF1bHQtdG9rZW4tcTUzYmYiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC5uYW1lIjoiZGVmYXVsdCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50LnVpZCI6ImVhNzE1YjJkLTJhYWUtMTFlNy1iZmJmLTAyMWQwOTNhMzRkMSIsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDpkZWZhdWx0OmRlZmF1bHQifQ.Kj0-NYBopRc8rMsX4NnKpJa570k2iamPOgCTdj3d93MW20girt4IgdAmR4v4kifQO-h5eYGVlfA3ftkPuWb5GbHDz9x7BoYc7b759i2cuX3AmtbCl5kNcbGY7_7JPIDkMHwwRj7FK7Y57eEFTstCxcpR4itqxzsRi7jc0nrrcbDkvlOkDhA93ID4ChPwE2PcsAf_LV9ds-gSzuyPIQt0qdxnQvI262AjgeNowbQhkYguoqZWJIE--AwpgSE0NiNpjcxiUx1HC2uaRSP3g9mMr2g4YQHRjxJwuz3fUkaSRNZyQEpyE5G5WKXTefc7h52R5Kphn2nT9gg6x175mrrnNQ

# Kubernetes cluster is nested within an Openstack cluster.
nested_mode: true

# Kubernetes API server IP.
kubernetes_api_server: 10.84.27.16

```