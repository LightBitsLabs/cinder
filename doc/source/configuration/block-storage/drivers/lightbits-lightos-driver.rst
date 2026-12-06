=======================
Lightbits Cinder Driver
=======================

The Lightbits(TM) OpenStack driver enables OpenStack
clusters to use Lightbits clustered storage servers. This documentation
explains how to configure Cinder for use with the Lightbits storage
backend system.

Supported operations
~~~~~~~~~~~~~~~~~~~~

- Create volume
- Delete volume
- Attach volume
- Detach volume
- Create image from volume
- Live migration
- Volume replication
- Thin provisioning
- Multi-attach
- Supported vendor driver
- Extend volume
- Create snapshot
- Delete snapshot
- Create volume from snapshot
- Create volume from volume (clone)
- Active active deployment support
- Volume retype (in place for a QoS policy change, host assisted otherwise)
- Multi Tenancy support

Lightbits OpenStack Driver Components
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Lightbits OpenStack driver has three components:

- Cinder driver
- Nova libvirt volume driver
- os_brick initiator connector

In addition, it requires the Lightbits ``discovery-client``, provided
with product. The os_brick connector uses the Lightbits
``discovery-client`` to communicate with Lightbits NVMe/TCP discovery
services.

The Cinder Driver
~~~~~~~~~~~~~~~~~

The Cinder driver integrates with Cinder and performs REST operations
against the Lightbits storage cluster. To enable the driver, add the following
to Cinder's configuration file

.. code-block:: ini

   enabled_backends = lightos,<any other storage backend you use>

and

.. code-block:: ini

   [lightos]
   volume_driver = cinder.volume.drivers.lightos.LightOSVolumeDriver
   volume_backend_name = lightos
   lightos_api_address = <TARGET_ACCESS_IPS>
   lightos_api_port = 443
   lightos_jwt=<LIGHTOS_JWT>
   lightos_default_num_replicas = 3
   lightos_default_compression_enabled = False
   lightos_api_service_timeout=30

- ``TARGET_ACCESS_IPS`` are the Lightbits cluster nodes access
  IPs. Multiple nodes should be separated by commas. For example:
  ``lightos_api_address =
  192.168.67.78,192.168.34.56,192.168.12.17``. These IPs are where the
  driver looks for the Lightbits clusters REST API servers.
- ``LIGHTOS_JWT`` is the JWT (JSON Web Token) that is located at the
  Lightbits installation controller. You can find the jwt at
  ``~/lightos-default-admin-jwt``.
- The default number of replicas for volumes is 3, and valid values
  for ``lightos_default_num_replicas`` are 1, 2, or 3.
- The default compression setting is False (i.e., data is uncompressed).
  The default compression setting can also be True to indicate that new
  volumes should be created compressed, assuming no other compression
  setting is specified via the volume type.
  To control compression on a per-volume basis, create volume types for
  compressed and uncompressed, and use them as appropriate.
- The default time to wait for API service response is 30 seconds per
  API endpoint.

Creating volumes with non-default compression, number of replica(s) and
multi tenancy can be done through the volume types mechanism. To create a
new volume type with compression or multi tenancy enabled:

.. code-block:: console

  $ openstack volume type create --property compression='<is> True' volume-with-compression

To create a new volume type with one replica:

.. code-block:: console

   $ openstack volume type create --property lightos:num_replicas=1 volume-with-one-replica

To create a new type for a compressed volume with three replicas:

.. code-block:: console

   $ openstack volume type create --property compression='<is> True' --property lightos:num_replicas=3 volume-with-three-replicas-and-compression

Then create a new volume with one of these volume types:

.. code-block:: console

   $ openstack volume create --size <size> --type <type name> <vol name>

Create a volume type for multi tenancy:

.. code-block:: console

   $ openstack volume type create --property lightos:project_name=project-01 type-with-mt

Quality of Service (QoS) Support
--------------------------------

The Lightbits driver allows administrators to better manage and optimize
storage performance by associating QoS policies with volume types.

- Administrators must first create the required QoS policy on the Lightbits
   cluster.
- Once the QoS policy is created, it can be linked to a volume type in
   the system using the policy's unique UUID.

Example:

.. code-block:: bash

   openstack volume type create LightbitsWithQos --property volume_backend_name=<backend_name> --property=lightos:qos_policy=<uuid>

A policy can also be given by its name, with ``lightos:qos_policy_name``.
A volume type sets one of the two properties, not both:

.. code-block:: bash

   openstack volume type create LightbitsWithQos --property volume_backend_name=<backend_name> --property=lightos:qos_policy_name=<name>

Retyping a volume between two volume types that differ only in
``lightos:qos_policy`` or ``lightos:qos_policy_name`` applies the new
policy to the volume in place, without a data migration. A retype that
changes anything else -- project, replica count, or compression -- or
that removes the policy, falls back to the regular host-assisted
migration.

Intelligent Cluster Management (ICM)
------------------------------------

``lightos_api_address`` can name an ICM service that fronts several
Lightbits clusters in place of the API servers of one cluster. The driver
detects ICM at startup from the answer to ``GET /api/v2/version``; no
option selects the mode. ICM decides which cluster each new volume is
created on. The driver records that cluster with the volume and reads its
NVMe subsystem and discovery endpoints from ICM at every attach.
Support for ICM is a technology preview.

.. code-block:: ini

   [lightos-icm]
   volume_driver = cinder.volume.drivers.lightos.LightOSVolumeDriver
   volume_backend_name = lightos-icm
   lightos_api_address = <ICM_IP>
   lightos_api_port = 443
   lightos_jwt = <ICM_JWT>

- ``lightos_jwt`` is a token issued by ICM. The driver does not renew it:
  once it expires every volume operation is refused, while volumes that
  are already attached keep serving I/O. Replace it in ``cinder.conf``
  and restart ``cinder-volume`` before it expires.
  The ICM administrator creates a user for Cinder and logs in once as
  that user to get the token. The token is the ``idToken`` field of the
  answer to ICM's login call, and is valid for one year unless ICM is
  configured otherwise:

  .. code-block:: console

     $ curl -X POST -u '<user>:<password>' https://<ICM_IP>/api/v2/icmlogin

  A new token comes from a new login.
- Every host that runs ``cinder-volume`` or ``nova-compute`` must reach the
  NVMe/TCP network of every cluster behind ICM.
- A QoS policy is given by name, with ``lightos:qos_policy_name``. The
  driver does not create policies: the administrator creates a policy of
  that name on every cluster behind ICM before using the volume type. A
  volume type with ``lightos:qos_policy`` is rejected behind ICM, because
  a policy UUID exists on one cluster only.
- ICM serves a single project. A volume type with a
  ``lightos:project_name`` other than that project fails to create
  volumes.
- A snapshot, and a volume created from a snapshot or from another
  volume, stay on the cluster of their source. Moving a volume between
  clusters with a migration or a retype is not supported.
- Clusters are added to ICM and removed from it with the ICM CLI, not
  through Cinder. A cluster that is added while ``cinder-volume`` runs
  needs no restart: new volumes can be placed on it and its volumes can
  be attached.
- While a cluster is removed from ICM its volumes stay in Cinder. Volumes
  that instances already use keep serving I/O, and a new attach of a
  volume of that cluster fails until the cluster is added to ICM again.
- Set ``lightos_api_address`` to the single address of ICM. While ICM is
  down, a volume operation waits for ICM and can fail; volumes that
  instances already use keep serving I/O.

A backend that points at ICM and a backend that points at the API servers
of one cluster can be enabled side by side, each with its volume type:

.. code-block:: ini

   [DEFAULT]
   enabled_backends = lightos,lightos-icm

   [lightos]
   volume_driver = cinder.volume.drivers.lightos.LightOSVolumeDriver
   volume_backend_name = lightos
   lightos_api_address = <TARGET_ACCESS_IPS>
   lightos_api_port = 443
   lightos_jwt = <LIGHTOS_JWT>

   [lightos-icm]
   volume_driver = cinder.volume.drivers.lightos.LightOSVolumeDriver
   volume_backend_name = lightos-icm
   lightos_api_address = <ICM_IP>
   lightos_api_port = 443
   lightos_jwt = <ICM_JWT>

.. code-block:: console

   $ openstack volume type create --property volume_backend_name=lightos lightbits
   $ openstack volume type create --property volume_backend_name=lightos-icm lightbits-icm

NVNe/TCP and Asymmetric Namespace Access (ANA)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Lightbits clusters expose their volumes using NVMe/TCP Asynchronous
Namespace Access (ANA). ANA is a relatively new feature in the
NVMe/TCP stack in Linux but it is fully supported in Ubuntu
20.04. Each compute host in the OpenStack cluster needs to be
ANA-capable to provide OpenStack VMs with Lightbits volumes over
NVMe/TCP. For more information on how to set up the compute nodes to
use ANA, see the CentOS Linux Cluster Client Software Installation
section of the Lightbits(TM) Cluster Installation and
Initial Configuration Guide.

Note
~~~~

In the current version, if any of the cluster nodes changes its access
IPs, the Cinder driver's configuration file should be updated with the
cluster nodes access IPs and restarted. As long as the Cinder driver
can access at least one cluster access IP it will work, but will be
susceptible to cluster node failures.

Driver options
~~~~~~~~~~~~~~

The following table contains the configuration options supported by the
Lightbits Cinder driver.

.. config-table::
   :config-target: Lightbits cluster

   cinder.volume.drivers.lightos

Active active deployment support
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
To enable active-active deployment, follow these steps:

1. Activate the active-active mode by setting the "cluster" option
   in the "DEFAULT" section.
2. Configure the Distributed Lock Manager (DLM) such as Redis or etcd
   in the "coordination" section.

These options should be added to the cinder.conf file:

.. code-block:: ini

   [DEFAULT]
   cluster = <cluster_name>

   [coordination]
   backend_url = <coordination_backend_url>

For more detailed instructions, please refer to the guidelines at::
https://docs.openstack.org/cinder/latest/contributor/high_availability.html
