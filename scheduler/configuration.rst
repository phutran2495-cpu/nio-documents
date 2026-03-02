Scheduler configuration
=======================

Scheduler reads the configuration values it needs from the analytics configuration (analytics.json) file. These includes the machines list (and associated roles), whether analytics processing is enabled, and other information.

For sharding related configuration (number of shards, sharding version, machines involved), which cannot be changed within a single day, scheduler also calls the ``/opt/nio/bin/nio_sharding_get_conf`` tool, which waits until 00:00 to return any changes made within the day.

For tasks that have timestamps of previous days (e.g. a weekly task than runs at the end of the week with a timestamp that goes back 7 days), the timestamp is passed to the tool so it can return the correct version of the configuration for that day (as the configuration might have changed multiple times in between).

Ops can check the currently applied (for new/current tasks) sharding configuration by running::

  /opt/nio/bin/nio_sharding_get_conf

The sharding configuration for a specific timestamp, can be got by adding the "--datestr YYYYMMDD" flag to the same command.

.. note::
  Scheduler will copy files and trigger cubes in dws even if there is no mrs in the machines list. The only prerequisite is to setup nio.api.conf_syncer variable which is empty string by default

Source-dependent toggles
------------------------

The scheduler checks a number of feature toggles in order to perform some tasks for not. Those are: ``scv.enabled``,
``dw_custom_feeds.enabled``, ``fraud.enabled``, ``dci.enabled``,
``dmp.sources.enabled``, ``dropped_calls.enabled``, ``event_analytics.enabled``.

Feature toggles
---------------

``nio.analytics.enabled``: When set to false, the scheduler will not run periodic tasks (1m, 5m, unit, hour, day, week, month). It can still run any previously queued tasks and cleanup, and well as perform tasks explicitly imported.

``mrs_fallback.enabled``: When set to true, and the machine is set as the primary MRS of a GR-MRS group, the scheduler will also copy select sources to the secondary (aka "fallback") MRS machine.

.. note::
  During 1.7 devepment ``nio.analytics.scheduler.v2.enabled`` controls whether the old (go) task scheduler (false) or the new python scheduler is used (true). This will be deprecated once 1.7 hits its final stages.
