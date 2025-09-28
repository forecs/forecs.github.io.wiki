killer.sh simulator questions:

1. Kubeconfig

extract the following information out of kubeconfig file: context names, current context, client-certificate of user.

2. Helm chart

Install the MinIO Operator using Helm in Namespace minio. Then configure and create the Tenant CRD:

Create Namespace minio

Install Helm chart minio/operator into the new Namespace. The Helm Release should be called minio-operator

Update the Tenant resource in /opt/course/2/minio-tenant.yaml to include enableSFTP: true under features

Create the Tenant resource from /opt/course/2/minio-tenant.yaml

Check all available Pods in the Namespace project-c13 and find the names of those that would probably be terminated first if the nodes run out of resources (cpu or memory).

3. Scale replicas

There are two Pods named o3db-* in Namespace project-h800. Scale these down to one replica.

4. Autoscaler, pod termination based on cpu or memory

Check all available Pods in the Namespace project-c13 and find the names of those that would probably be terminated first if the nodes run out of resources (cpu or memory).

5. Kustomize 

Previously the application api-gateway used some external autoscaler which should now be replaced with a HorizontalPodAutoscaler (HPA).
Using the Kustomize config at /opt/course/5/api-gateway do the following:

Remove the ConfigMap horizontal-scaling-config completely
Add HPA named api-gateway for the Deployment api-gateway with min 2 and max 4 replicas. It should scale at 50% average CPU utilisation
In prod the HPA should have max 6 replicas
Apply your changes for staging and prod so they're reflected in the cluster

6. PersistentVolume and PersistentVolumeClaim

Create a new PersistentVolume named safari-pv. It should have a capacity of 2Gi, accessMode ReadWriteOnce, hostPath /Volumes/Data and no storageClassName defined.
Next create a new PersistentVolumeClaim in Namespace project-t230 named safari-pvc . It should request 2Gi storage, accessMode ReadWriteOnce and should not define a storageClassName. The PVC should bound to the PV correctly.
Finally create a new Deployment safari in Namespace project-t230 which mounts that volume at /tmp/safari-data. The Pods of that Deployment should be of image httpd:2-alpine.

7. show resource script

Write two bash scripts which use kubectl:
Script /opt/node.sh should show resource usage of nodes
Script /opt/pod.sh should show resource usage of Pods and their containers

8. node upgrade

Update the node's Kubernetes to the exact version of the controlplane
Add the node to the cluster using kubeadm

9. ServiceAccount and Secrets

There is ServiceAccount secret-reader in Namespace project-swan. Create a Pod of image nginx:1-alpine named api-contact which uses this ServiceAccount.

Exec into the Pod and use curl to manually query all Secrets from the Kubernetes Api.

10. Role and RoleBinding

Create a new ServiceAccount processor in Namespace project-hamster. Create a Role and RoleBinding, both named processor as well. These should allow the new SA to only create Secrets and ConfigMaps in that Namespace.

11. DaemonSet

Use Namespace project-tiger for the following. Create a DaemonSet named ds-important with image httpd:2-alpine and labels id=ds-important and uuid=18426a0b-5f59-4e10-923f-c0e078e82462. The Pods it creates should request 10 millicore cpu and 10 mebibyte memory. The Pods of that DaemonSet should run on all nodes, also controlplanes.

12. Deployment

Create a Deployment named deploy-important with 3 replicas
The Deployment and its Pods should have label id=very-important
First container named container1 with image nginx:1-alpine
Second container named container2 with image google/pause
There should only ever be one Pod of that Deployment running on one worker node, use topologyKey: kubernetes.io/hostname for this

13. Gateway API replaces Ingress 

Create a new HTTPRoute named traffic-director which replicates the routes from the old Ingress
Extend the new HTTPRoute with path /auto which redirects to mobile if the User-Agent is exactly mobile and to desktop otherwise

14. Cluster certificate renew

two ways to check kube-apiserver server certificate using openssl and kubeadm
kubeadm command to renew the kube-apiserver certificate

15. NetworkPolicy

create a NetworkPolicy called np-backend. It should allow the backend-* Pods only to:

Connect to db1-* Pods on port 1111
Connect to db2-* Pods on port 2222

Note: All Pods in the Namespace run plain Nginx images. This allows simple connectivity tests like: k exec POD_NAME -- curl POD_IP:PORT

16. CoreDNS

Backup CoreDNS configuration yaml and Update the CoreDNS configuration in the cluster so that DNS resolution for SERVICE.NAMESPACE.custom-domain will work exactly like and in addition to SERVICE.NAMESPACE.cluster.local

17. Containerd
__
In Namespace project-tiger create a Pod named tigers-reunite of image httpd:2-alpine with labels pod=container and container=pod. Find out on which node the Pod is scheduled. 
Ssh into that node and find the containerd container belonging to that Pod.
Using command crictl, get the ID of the container, the info.runtimeType and the logs of the container

Preview:
1. ETCD

find out the following information about etcd: 
Server private key location
Server certificate expiration date
Is client certificate authentication enabled

2. Kube-Proxy iptables

For this perform the following in Namespace project-hamster:
Create Pod p2-pod with image nginx:1-alpine
Create Service p2-service which exposes the Pod internally in the cluster on port 3000->80
Write the iptables rules of node cka3962 belonging the created Service p2-service into file /opt/course/p2/iptables.txt
Delete the Service and confirm that the iptables rules are gone again

3. Change Service CIDR

Create a Pod named check-ip in Namespace default using image httpd:2-alpine

Expose it on port 80 as a ClusterIP Service named check-ip-service. Remember/output the IP of that Service

Change the Service CIDR to 11.96.0.0/12 for the cluster

Create a second Service named check-ip-service2 pointing to the same Pod
