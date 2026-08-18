# 11 Orchestration and Management Interfaces
This section defines how Container Orchestration Systems (CO)  interact with the Storage Systems to associate workloads with Data from the Storage Systems. Depending on the Data Access Interfaces, different layers may be involved.

## 11.1 Volumes - block stores and filesystems

A Container Orchestration System (CO) such as Kubernetes can support multiple interfaces to interact with the Storage System.

The Storage System can:
- (A) support control plane interface API directly and interact directly with the orchestrator or
- (B) interact with the orchestrator via an API Framework layer or other Tools.

The orchestrator can use the control plane interfaces (A) or (B) to support the request for a volume and may also be able to use the interface to dynamically provision a volume.

Workloads consume (C) storage from storage systems over various data access interfaces.

The underlying storage infrastructure layer can be software-based commodity storage, cloud storage, or enterprise storage.  The management layer provides an abstraction over the complexity of various storage systems.

Whether to use (A) or (B) depends on user requirements and capabilities supported by the storage system.  (A) has been primarily focusing on dynamically provisioning storage (or pre-provisioning storage) for workloads, although more advanced functionality may be added in the future.  (B) may also support discovery, automation, and other data services such as data protection, data migration, or data replication in addition to provisioning.

There are on-going discussions in Kubernetes to provide more advanced functionality such as data protection.  At the time of this writing, a Data Protection Working Group was formed with collaboration between Kubernetes SIG-Storage and SIG-Apps to promote this objective  (https://github.com/kubernetes/community/blob/master/wg-data-protection/charter.md).

### 11.1.1 Control Plane Interfaces

“Control-Plane Interfaces” refers to storage interfaces for CO.  It includes Native Interfaces such as Kubernetes Native Drivers and Docker Volume Driver Interface as well as External Interfaces such as Kubernetes Flexvolume and Container Storage Interface.

#### 11.1.1.1 Container Storage Interface

Container Storage Interface (CSI) is an industry standard to define a set of storage interfaces so that a storage vendor can write one plugin and have it work across a range of Container Orchestration (CO) Systems.  COs supporting this specification include Kubernetes, Mesos, and Cloud Foundry.  Other companies, including storage vendors, have also been helping with the design.  It has evolved to become the volume driver interface of the future for Container Orchestration Systems.

CSI has three gRPC services: controller, node, and identity services.  Identity service provides info and capabilities of a plugin.  Controller service supports create and delete volume, create and delete snapshot, attach and detach volume, and expand volume.  Node service supports mount and unmount volume, and expand volume.  For more details, see the spec here: https://github.com/container-storage-interface/spec

CSI v1.0.0 was released in November 2018 and v1.2.0 was released in October 2019.  The Kubernetes implementation of CSI has been promoted to GA in the Kubernetes v1.13 release (https://kubernetes.io/blog/2019/01/15/container-storage-interface-ga/).  At the time of this writing, both Mesos and Cloud Foundry have implemented experimental CSI drivers.

#### 11.1.1.2 Kubernetes Native Drivers

This refers to Kubernetes in-tree volume drivers that extend Kubernetes volume interfaces to support block and file storage systems.  Kubernetes has the following concepts for storage:

- Persistent Volume (PV) is a piece of storage provisioned by an administrator on the storage system.
- Persistent Volume Claim (PVC) is the storage requested by a user. Kubernetes cluster will try to find a matching PV that matches the PVC request.
- PV can be pre-provisioned or dynamically provisioned. Dynamic provisioning is done using a Storage Class created by an administrator. Storage Class defines different levels of services that a storage system can provide. Kubernetes manages the life cycle of PVs and PVCs. Data on a volume can persist beyond the lifetime of a pod that consumes the volume.

Kubernetes in-tree volume drivers can support the following functionalities: create and delete volume, attach and detach volume, mount and unmount volume, and expand volume.

https://kubernetes.io/docs/concepts/storage/
https://kubernetes.io/docs/concepts/storage/volumes/#types-of-volumes

Kubernetes Storage SIG is in the process of moving these in-tree drivers out of tree, in favor of CSI drivers.  There is a design spec aiming to seamlessly migrating from in-tree drivers to CSI which would allow CSI drivers to handle volume provisioning requests as a proxy for in-tree drivers:

https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/20190129-csi-migration.md

In Kubernetes 1.17 release, this CSI migration feature has been promoted to beta.  Cloud provider volume drivers will be the first ones targeted to move from in-tree to CSI.  The plan is to remove cloud provider in-tree drivers (AWS EBS, GCE PD, OpenStack Cinder, Azure, and vSphere) in Kubernetes 1.21 release.  After that, plans will be made to migrate other in-tree drivers.

#### 11.1.1.3 Docker Volume Driver Interface

Docker volumes can be used to persist data in Docker.  Docker provides a mechanism for storage vendors to write a volume driver so that remote storage systems such as Amazon EBS can be used to provide volumes for a docker container.  This allows data volumes to persist beyond the lifetime of a single Docker host. If a plugin registers itself as a VolumeDriver when activated, it must provide the Docker Daemon with writable paths on the host filesystem. The Docker daemon provides these paths to containers to consume. The Docker daemon makes the volumes available by bind-mounting the provided paths into the containers.

Supported Docker volume driver interfaces include Create, Remove, Mount, Unmount, Path, Get, List, and Capabilities.

https://docs.docker.com/storage/
https://docs.docker.com/engine/extend/plugins_volume/

#### 11.1.1.4 K8S Flexvolume
Kubernetes Flexvolume provides interfaces to initialize a driver, to attach/detach a volume to/from a host, and to mount/unmount a volume on/from the host.  These functions will be executed by the Kubelet component in Kubernetes.

Flexvolume does not provide interfaces to provision/deprovision a volume.  A dynamic provisioner can be developed to provision/deprovision a volume and be used together with the Flexvolume plugin.

Flexvolume is also an out-of-tree plugin.  Since the plan is to use out-of-tree CSI drivers in the future, new features will not be added to support Flexvolume although existing features in Flexvolume are still supported.

https://github.com/kubernetes/community/blob/master/contributors/devel/flexvolume.md

Note that there is an effort underway to move the core Kubernetes component images to distroless.  One side effect is that shell access (and possibly other common Linux utilities you may depend on) is unavailable inside these containers.  Flexvolume drivers requiring master installation (in controller-manager) will have issues starting up if they depend on these utilities.  Note this doesn't impact drivers running on Kubelet only.

### 11.1.2 Frameworks and other tools

“Frameworks and other tools” are extensions of CO’s “Control-Plane Interfaces”.  In addition to provisioning and managing storage, this extended control plane can also support discovery, automation, data protection, data migration, disaster recovery, monitoring, analytics, performance tuning, and data lifecycle management, etc.

Some examples of frameworks and other tools described in this section include OpenSDS, Rook and Velero.

## 11.2 Application API

Currently the Control-Plane Interfaces, the storage interfaces supported by COs, do not include object stores, key value stores, and databases, although there is ongoing work in Kubernetes trying to fill the gaps of object store support.  Some Frameworks and Tools have support for object stores, key value stores, and databases.  Some examples will be given in the following section.

Note that there is an extension API called Service Catalog that enables applications running in Kubernetes clusters to use external managed software offerings, such as a datastore service offered by a cloud provider.

https://kubernetes.io/docs/concepts/extend-kubernetes/service-catalog/

### 11.2.1 Object Stores

Some management interfaces provide a way to directly deploy object storage and allow object storage to be consumed by containers through the object interface (usually S3).  Rook’s support of Minio is a good example of this.  REX-Ray has integration with object storage as well.  OpenSDS has built object storage support via S3 APIs.

There are also ways to connect persistent volumes provisioned for containers to object store on premise or in the cloud.
- For cloud storage such as Google Cloud Persistent Disks or Amazon Elastic Block Storage, a snapshot of a PVC for block storage will be uploaded to the object store somewhere in the cloud as part of the snapshot creation process.
- Some other management interfaces provide a similar approach that uploads a snapshot created for a block storage to an object store on premise or in the cloud.
- Some management interfaces also provide a separate backup API that takes a volume or snapshot from a block storage and backs it up to an object store.
- At the time of this writing, there are ongoing discussions in Kubernetes to provide a separate backup API that could backup a volume to a remote backup device such as an object store.
- At the time of this writing, there is ongoing work in Kubernetes that allows a S3 bucket to be provisioned as a first class resource, similar to how a persistent volume is provisioned.

### 11.2.2 Key-Value Stores
It is possible for a management interface to provide a way to deploy and manage key value stores, similar to how databases can be deployed and managed by the management interface.

### 11.2.3 Databases
Management interface can provide a way to deploy and manage databases.  For example, Rook provides an operator to deploy and manage CockroachDB and YugabyteDB clusters.  Another CNCF storage project Vitess (https://vitess.io) also provides an operator to manage MySQL clusters.
