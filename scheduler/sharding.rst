========
Sharding
========

Sharding Concepts
-----------------

**shards**: A number of smaller files a larger file is split into, in a way such that not two smaller files with the same shard number on the filename have entries belonging to the same ``user``.

This allows these files to be aggregated independently, even for aggregations that need to count unique users, and then summed to get the same result as aggregating the original (bigger) file.

**mrs shard**: a new role applied to machines that do shard processing and send their aggregated state to the MRS (is_mrs_shard=true).

**dw shard**: a new role applied to machines that do shard processing and send their aggregated state to the DW machine (is_dw_shard=true).


Configuration
-------------

Sharding is configurated via nio-conf.

There is a number high-level settings under the ``nio.analytics.sharding`` key which controls the overall behavior, and per-machine sharding configuration in ``nio.machines`` entries .

High-level sharding config
--------------------------

The ``nio.analytics.sharding.shard_function`` key defines the hashing method used to split source files into shards. It's currently set to 'A', and it should not be touched at any circumstance, except after communication with the analytics directors.

The ``nio.analytics.sharding.num_shard_files`` key defines in how many smaller files ("shards") a sharded source file will be split into. Unless instructed otherwise in the future, either 1 (no sharding) or 12 (12 shards) should be used.

The ``nio.analytics.sharding.sources`` key lists the sources for which sharding is desired. Unless instructed otherwise in the future, either ``[]`` (no sharding) or one of: ``["flows", "http", "usage"]``, ``["flows", "http"]`` or ``["usage"]`` should be used. Note that, as per the enumeration before, the sources "flows" and "http" have to be enabled together, whereas "usage" can also be enabled on its own.

Per-machine sharding config
---------------------------

When sharding is used ``brokers`` (is_broker=true) and ``mrs_shard`` (is_mrs_shard=true) machines must declare:

- which sharded_sources (from the available ``sharding.sources``) they want to receive through the ``nio.machines.*.sharded_sources`` key.

-  with which shard numbers (between 1 and ``num_shard_files``) through the ``nio.machines.*.required_shards`` key.

``aggregates`` (is_aggregate=true) machines should list which brokers they send shards too, and brokers should list which shard machines they send shards to (via the ``shard_receivers`` key).

.. note::
  Note: Machines with aggregate are relevant here, because only the sources produced by those machines (flows, http) are supported for sharding.

Sharding workflow
-----------------

Sharding scheduling works via the usual “push”-based scheduler mechanism:

Aggregate machines (is_aggregate=true) send sharded sources (flows and http, and/or usage) as shards to the brokers listed as their shard_receivers based on each broker’s required_shards and the sharded_sources it declares.

Broker machines then send sharded source files to the mrs_shard and dw_shard machines listed as their shard_receivers based on each recipient’s required_shards and the sharded_sources it is configured it declares.

mrs_shard and dw_shard machines aggregate the shards they received, and send them as cube state files to the mrs (and/or dw) machine listed as their shard_receivers.

The MRS (or DW) machine then merges the state files they have received from each shard and produce the final aggregated files.

Example config
--------------

Example sharding config. Note that the names like "ncore1", "broker1", etc., are stand-ins for the hostnames of the machines with the respective roles::

  ncore1
  shard_receivers: ["broker1", "broker2"]

  ncore2
  shard_receivers: ["broker1", "broker2"]

  broker1:
  sharded_sources: ["flows", "http"]
  shard_receivers: ["mrs_shard1", "mrs_shard2"]
  required_shards: [1,2,3,4,5,6]

  broker2:
  sharded_sources: ["flows", "http"]
  shard_receivers: ["mrs_shard1", "mrs_shard2"]
  required_shards: [7,8,9,10,11,12]

  mrs_shard1:
  sharded_sources: ["flows", "http"]
  shard_receivers: ["mrs"]
  required_shards: [1,2,3,4]

  mrs_shard2:
  sharded_sources: ["flows", "http"]
  shard_receivers: ["mrs"]
  required_shards: [5,6,7,8,9,10,11,12]

  mrs:
  hostname: mrs

Under this setup:

(a) ncore1 sends shards 1-6 to broker1 and shards 7-12 to broker2.

(b) broker1 then sends shards 1-4 to mrs_shard1, and shards 5-6 to mrs_shard2, and broker2 sends shards 7-12 to mrs_shard2.

(c) each mrs_shard then sends its aggregated-shards to the mrs for final merging.

Enabling sharding in a customer setup
-------------------------------------

First ensure that in machines list exist at least one machine with broker role and at least one machine with mrs_shard role. Also all probes should be able to connect to all brokers and all brokers should be able to connect to all shard machines.

Afterwards, use the sharding_config_helper tool to setup sharding configuration. The defaults are: sharded sources are flows and http each of one is splitted to n shards files, where n the number of machines with role mrs_shard and distributed equally to brokers and shard machines.::

  sudo /opt/nio/bin/sharding_config_helper --action auto-config --reset-config
  conf_sync.sh

Number of shard files could be also set manually, to any number greater or equal to the number of mrs_shard machines before running sharding helper tool, but is recommended to be equal to the number of shard machines in order to restrict ssh and rsyncs between servers. In case of no sharding, e.g. nio.analytics.sharding.sources is an empty list, leave num_shard_files in the default number which is 1.::

  sudo conf-edit nio.analytics.sharding.num_shard_files=12

It is critical that all shard machines have the same packaged (dna) and local (cf) cubes configs. To check this run the following command for flows/http in each shard machine and compare the hashes.::

  sudo -u nio /opt/nio/bin/cubes_toggler --role mrs_shard --interval unit --datasource flows --get-cubes-dir-hash
  sudo -u nio /opt/nio/bin/cubes_toggler --role mrs_shard --interval hour --datasource flows --get-cubes-dir-hash

Remove or Add a machine from machines list
------------------------------------------

When removing or adding a new machine: probe that generates flows/http logs, broker, mrs/dw shard, then the change will take affect after midnight. This is happening because for daily aggregations a state file is used, so the same shards should be sent to the same shard machines until the end of the day. This is the reason why when a machine is removed from machines list it should not be unlinked until all aggregations for the runnning day finish.
After setting the new machines list in mrs, use the sharding tool to change sharding configuration.::

  sudo /opt/nio/bin/sharding_config_helper --action auto-config --reset-config
  conf_sync.sh

Special Case:
If a machine has to be removed immediately, because it is unreachable for example, then do the following:

1. Remove it from machines list and unlink it

2. Run sharding tool like shown below (without using --reset-config arg) and sync configuration to all machines.::

    sudo /opt/nio/bin/sharding_config_helper --action auto-config
    conf_sync.sh

3. Finally, overwrite in all machines the sharding config.::

    sudo cp /etc/opt/nio/analytics/sharding/.sharding.json.current /etc/opt/nio/analytics/sharding/sharding-v0-$(date +"%Y-%m-%d").json

Invariants
----------

Some things that must hold for a correct configuration:

A shard-group is defined as machines with the same is_X_shard role (e.g. all mrs_shards are one group, and all dw_shards are another group).

The union of required_shards of machines in the same shard-group should include all numbers in [0, to num_shard_files).

For example, if we have num_shard_files=12 and 3 mrs_shard machines, then each should require any shard number between 0 and 11, but no pair of them should ask for the same shard number, and between them they must ask for all 12 shard numbers.

So, e.g. mrs_shard1.required_shards=[0,1,2], mrs_shard2.required_shards=[3,4,5,6,7],
mrs_shard3.required_shards=[8,9,10,11] is fine, since no shard number is required by more than 1 mrs shard machine, and no shard number is left out.

.. note::
  Note: each mrs_shard doesn't need to require a sequential range of shard numbers, but it's simpler to configure them this way.

.. note::
  None: dw_shards are not supported atm.

Machines in the same shard-group should (between them) list the same “sharded_sources” and receive all of the shard files for each of those sources (again, equal to num_shard_files).

These invariants basically say that the shard machines in a group (e.g. the mrs_shard machines) should be configured so thay they receive all the shards files produced.

This example configuration for example, violates this rule::

  num_shard_files: 12

  mrs_shard1:
  required_shards: [1,2]

  mrs_shard2:
  required_shards: [10,11,12]

The reason is that the files with shard number 3,4,5,6,7,8,9 are not set to be received by any of the two mrs_shard machines.


Enable additional sharding sources
----------------------------------

A new DNA Analytics option has been introduced for the sharding of usage sources.

Before 1.10 MRS sharding was only allowed for ``flows`` and ``http`` sources. From 1.10 onwards, the option to shard ``usage`` sources is also available.

Customer setups with sharding enabled (and MRS-shard machines on their DNA network) can update their configuration to start sharding usage sources as well.

To do this IFF the customer wants usage sharding enabled, do:

(1) Add the "usage" source in the nio.analytics.sharding.sources list:

::

  $ sudo conf-edit nio.analytics.sharding.sources+='"usage"'
  {}

(2) Update brokers and mrs-shard machines' entries in the nio.machines list to define which broker and shard machine(s) will process usage shards, by adding the ``usage`` source to broker and mrs-shard machines' sharded_sources list.  **Because this requires updating too many machine list entries, and is error prone, you are advised to use the sharding config helper tool, which will automatically update and save the configuration**

How to use the tool::

  $ sudo /opt/nio/bin/sharding_config_helper --action auto-config
  Successful Validation of sharding configuration
  New configuration saved {}

(3) Sync the configuration (via conf_sync.sh)

Whenever it is configured, it will start being effective for the next calendar day aggregations (e.g. if configured at 15:00pm on day X, it will be activated on 00:00 day X+1).



