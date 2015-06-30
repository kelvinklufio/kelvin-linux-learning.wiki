OpenStack is collection of open source projects that provide you with cloud operating platform in massively scalable way in that, you can operate a cloud network infrastructure in order to provide IaaS. It was founded by Rackspace Hosting and NASA. The history behind the OpenStack is such that, before, NASA was a user of the Eucalyptus open source cloud project before scalability issues in their Nebula project meant that they needed to develop their own technologies in space; but a contribution of Rackspace Cloud Files platform combined with the Nebula software from NASA led to initial birth of OpenStack.

The OpenStack is a combination of three(3) main components:
1. OpenStack Compute(Nova) this is used in managing and offering virtual machines upon many hypervisors including   QEMU and KVM. This is analogous to the Amazon Elastic Compute Cloud(EC2).

2. OpenStack Object Store(Swift)this is used to provide redundant storage for static objects. This service is scalable to massive data sizes and theoretically can provide infinite storage. It is analogous to Amazon Simple Storage Service(S3)

3. OpenStack Image Service(Glance)this provide storage for virtual disk, kernel and images. Glance is also used to provide image registration and querying services. It accept images in many formats including Amazon Machine Image(AMI), Amazon Kernel Image(AKI), Amazon Ramdisk Image(ARI).

Taking the Openstack Compute(Nova) for example, its operation is such that all services provided by it is accessible via the API that is compatible with the AWS EC2 and the main components of it are the followings:
nova-api, rabbitqm-server, nova-compute, nova-network, nova-volume and nova-scheduler.

