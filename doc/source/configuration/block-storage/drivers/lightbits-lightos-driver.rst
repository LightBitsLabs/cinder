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
- Manage and unmanage volumes (requires Lightbits 3.16 or newer)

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

Retyping a volume between two volume types that differ only in
``lightos:qos_policy`` applies the new policy to the volume in place,
without a data migration. A retype that changes anything else --
project, replica count, or compression -- or that removes the policy,
falls back to the regular host-assisted migration.

Managing existing volumes
-------------------------

A volume created on the Lightbits cluster outside of Cinder can be brought
under Cinder management. This requires Lightbits 3.16 or newer. Refer to the
volume by its Lightbits name or UUID:

.. code-block:: console

   $ cinder manage --volume-type <type> <host> <lightbits volume name>
   $ cinder manage --volume-type <type> --id-type source-id \
       <host> <lightbits volume UUID>

The driver looks the volume up in the Lightbits project named by the
``lightos:project_name`` of the volume type, or ``default``. It refuses a
volume that

- is not ``Available``,
- is connected to a host,
- has an ACL other than ``ALLOW_NONE``. Hosts already on the ACL would
  keep their access behind Cinder's back, so clear them first,
- is already managed by Cinder.

To manage the volume the driver first renames it to the name Cinder uses
for the new volume. Then, where needed, it sets the IP ACL to
``ALLOW_NONE`` when ``lightos_use_ipacl`` is enabled, as Cinder does for
the volumes it creates, applies the ``lightos:qos_policy`` of the volume
type, and grows the volume to a whole number of GiB. If any of that fails
the old name is restored. The data is not touched.

``cinder manageable-list <host>`` lists the volumes of the ``default``
project and of every project named by a volume type that can land on this
backend: its ``volume_backend_name`` matches or is unset. A volume is listed
as safe to manage when the checks above pass. Its project and UUID are shown
in the extra info; manage it with a volume type naming that project. A
project that does not exist or that the cluster user cannot see is skipped
with a warning; any other failure to list a project fails the command rather
than return a partial list.

Unmanaging a volume leaves it on the cluster as it is, under the name Cinder
gave it. Managing and unmanaging snapshots is not supported.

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
