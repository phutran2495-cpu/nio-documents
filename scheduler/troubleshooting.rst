
===============
Troubleshooting
===============

Monitoring ETL activity
=======================

Scheduler logging
-----------------

Scheduler's log is available in ``/var/opt/nio/log/task.log``.

Scheduler actions (copy, cubes, preaggregate, etc.) are logged on the respective machine that they have occured.

ETL logging
-----------

The ETL script ``cubes.sh`` that is triggered via the scheduler, outputs its own activity in the ``/var/log/messages`` system-wide log.

Lines marked as ``operation=CubesRun`` report individual runs ("passes") of an ETL run (where a pass is either running cubes with a JSON file or a shell script).

The ``pass`` field on a CubesRun line shows the source/interval/pass-file combo. For example the entry::

    Mar  9 23:33:57 pocket-ath-munp2 nio[22290]: interval_type=unit interval=20210309-2300 msgtype=PERF component=analytics.cubes operation=CubesRun datasource=nlive pass_type=dna pass=unit/nlive/16_business_sales_area_rat.sh role=mrs elapsed_sec=0

Reports the time taken for the pass 16_business_sales_area_rat.sh, of the nlive source (or "datasource") of the unit (30m) interval starting on 20210309-2300.

For historical reasons, what the scheduler calls a source is reported in this log as ``datasource``, what the scheduler calls an interval is report as ``interval_type``, and what the scheduler calls a timestamp it's reported as ``interval``.

Two other importand fields to check are ``role`` (which shows under what role is this ETL pass run, either sharding (mrs_shard) or full-aggregation/merging (mrs), and ``pass_type`` (which shows whether the ETL run concerns Mobileum regular pipeline -aka DNA- or Custom Feeds).

Lines marked as ``operation=CubesOverallRun`` report the full status and/or time passed for the overall ETL run of a source/interval/timestamp combo (that is, for all its individual cubes and shellscript passes).

This line shows an example CubesOverallRun log::

    Mar  9 23:45:31 pocket-ath-munp2 nio[25689]: interval_type=1m interval=20210309-2342 msgtype=PERF component=analytics.cubes operation=CubesOverallRun datasource=user elapsed_sec=26


Scheduler metrics
-----------------

There are a number of Zabbix keys available that report scheduler metrics such as copy success rate and slow copies (for broker machines), succesful unit flows and http cubes, and hour usage cubes.

Check the Scheduler KPIs section for more information.

Scheduler lag
-------------

Scheduler lag is the time of the oldest queued (not running) task in the cubes table.

You can check it with the command::

    /opt/nio/bin/scheduler -lag

A large lag value usually points to slow availability of files from one or more ncore, nlive, aggregate or broker machine.

To see what causes the lag, run ``/opt/nio/bin/scheduler -list`` to get a listing of all the tasks in the queue (running, waiting, and preparing to run). Check for the older tasks that are in waiting status - this tells you what source is causing the issue and for what timestamp.

You can then look at the relevant directory to see which machines have send that source and timestamp combo (and by exclusion, which machines have not yet sent their copies).

You can also query the task-audit table to see the succesulf copies of that source for the specific timestamp and interval.

To get all copy tasks in mrs_shard machine, expected copies is number of shards::

     /opt/nio/bin/scheduler -list-audit '{"uuid": "<flows,unit,2021-03-09 10:00:00>", "host": "localhost", "role": "mrs_shard", "action": "copy"}'

To get all copy tasks in (main) mrs, expected copies is number of mrs shard machines::

    /opt/nio/bin/scheduler -list-audit '{"uuid": "<flows,unit,2021-03-09 10:00:00>", "host": "localhost", "role": "mrs", "action": "copy"}'

A copy task is followed by a cubes task, list cubes task for a specific source, interval and timestamp for step one, which is save-shard-state. Notice that expected cnt is number of shards::

    /opt/nio/bin/scheduler -list-audit '{"uuid": "<flows,unit,2021-03-09 10:00:00>", "host": "localhost", "role": "mrs_shard", "action": "cubes"}'

For step two, which is load-saved-shards and merge them. Notice that expected cnt is number of shard machines::

    /opt/nio/bin/scheduler -list-audit '{"uuid": "<flows,unit,2021-03-09 10:00:00>", "host": "localhost", "role": "mrs", "action": "cubes"}'

For any other unsharded source use the queries with role ``mrs``. Expected number of copies is number of nlive or ncore machines (depends on source). Also, notice that uuid has the following format: ``<source,interval,local date>``

.. csv-table::
  :header: "DataSource", "Base Interval", "Filename", "Source Machine", "Destination Directory"

  "flows", "unit", "flows", "aggregate", "/var/opt/nio/aggregations"
  "http", "unit", "http", "aggregate", "/var/opt/nio/aggregations"
  "usage", "hour", "mcc.mnc.app_category.app.app_component", "nlive", "/var/opt/nio/aggregations"
  "usage", "hour", "tethered_device.app_category.app.app_component", "nlive", "/var/opt/nio/aggregations"
  "chatacct", "unit", "chatacct", "ncore", "/var/opt/nio/aggregations"
  "competitors", "unit", "competitors", "ncore", "/var/opt/nio/aggregations"
  "cookie", "unit", "cookie", "ncore", "/var/opt/nio/aggregations"
  "mobilestores", "unit", "mobilestores", "ncore", "/var/opt/nio/aggregations"
  "ottcall", "unit", "ottcall", "ncore", "/var/opt/nio/aggregations"
  "sshproxyfraud", "unit", "sshproxyfraud", "ncore", "/var/opt/nio/aggregations"
  "search", "unit", "search", "ncore", "/var/opt/nio/aggregations"
  "torrent", "unit", "torrent", "ncore", "/var/opt/nio/aggregations"
  "useridentity", "unit", "useridentity", "ncore", "/var/opt/nio/aggregations"
  "userinfo", "unit", "userinfo", "ncore", "/var/opt/nio/aggregations"
  "youtube", "unit", "youtube", "ncore", "/var/opt/nio/aggregations"
  "vsa", "unit", "vsa.youtube_datapoints", "ncore", "/var/opt/nio/aggregations"
  "nlive", "unit", "", "nlive", "/var/opt/nio/historical/30m/<source nlive>/"
  "dropped_calls", "1m", "user.cgi.rat.dropped_calls", "nlive", "/var/opt/nio/alerts/rating/1m/user/%Y-%m-%d/"
  "events", "1m", "event.user", "nlive", "/var/opt/nio/alerts/rating/1m/event/%Y-%m-%d/"
  "user", "1m", "user.rat", "nlive", "/var/opt/nio/alerts/rating/1m/user/%Y-%m-%d/"
  "gtpc_subs", "1m", "interface.xdr_outcome.nio_proc_group.cause.roaming_direction.roaming_country.roaming_operator.operator_group.iot.imsi.msisdn", "nlive", "/var/opt/nio/alerts/rating/1m/interface/%Y-%m-%d/"
  "user", "5m", "user.rat", "nlive", "/var/opt/nio/alerts/rating/aggr_5m/in/user/%Y-%m-%d-%H/"
  "alerts", "5m", "", "nlive", "/var/opt/nio/alerts/aggr_5m/in/<prefix>/%Y-%m-%d-%H/"
  "tethering", "5m", "imsi.tethered_device.tethering_device", "nlive", "/var/opt/nio/historical/aggr_5m/in/imsi/%Y-%m-%d-%H/"
  "copy_cf", "unit", "", "ncore", "/var/opt/nio/feeds/nio/cf_extractions"

Scheduler tasks audit table
---------------------------

Tasks audit table can be queried either manually with sql commands or with cli commands.

Get failed copy tasks for a specific aggregation interval, source and granularity::

    /opt/nio/bin/scheduler -list-audit '{"uuid": "<flows,unit,2021-03-09 10:00:00>", "host": "localhost", "role": "mrs", "action": "copy", "status": "failed"}'

Get all failed tasks::

    /opt/nio/bin/scheduler -list-audit '{"status": "failed"}'

In a probe, get all copy tasks that failed to be inserted in mrs with hostname foo::

    /opt/nio/bin/scheduler -list-audit '{"action": "copy", "host": "foo", "status": "failed"}'

With sql login to tasks database::

    sudo /opt/nio/bin/nio_psql pg_tasks

Get database timezone::

    show timezone;

Assuming that timezone is ``Europe/Athens``, get all failed unit cubes tasks of a day for source flows::

    SELECT
        id,
        uuid,
        action,
        source,
        count,
        timestamp as utc_date,
        timestamp at time zone 'utc' at time zone 'Europe/Athens' as local_date,
        arg,
        created,
        started,
        retried,
        interval,
        status,
        host,
        retry,
        role
    FROM tasks_audit
    WHERE timestamp at time zone 'utc' at time zone 'Europe/Athens' >= '2021-03-09 00:00:00'
    AND timestamp at time zone 'utc' at time zone 'Europe/Athens' <= '2021-03-09 23:30:00'
    AND action = 'cubes'
    AND source = 'flows'
    AND interval = 'unit'
    AND status = 'failed'
    ORDER BY timestamp;

Managing tasks
===============

Use one of the following commands to list tasks::

    sudo -u nio /opt/nio/bin/scheduler -list
    sudo -u nio /opt/nio/bin/scheduler -pretty-list

Use one of the following commands to list audited tasks::

    sudo -u nio /opt/nio/bin/scheduler -list-audit
    sudo -u nio /opt/nio/bin/scheduler -pretty-list-audit

By default up to 16 characters are displayed in each column of listed audit tasks. To view all content add ``-max-column-width 0`` or ``-max-column-width <integer>`` to truncate more or less characters.

Bumping tasks
-------------

Get tasks's ID and bump it, or write more ids separated by whitespace::

    sudo -u nio /opt/nio/bin/scheduler -bump <ID>

Bump a partial cubes task for example: A cubes task in an mrs_shard machine has been rerun that resulted in a partial cubes task in main mrs. Another case is when a probe has an issue and is not going to bump cubes task in mrs.

Unblocking tasks
----------------

Get tasks's ID and unblock it, or write more ids separated by whitespace::

    sudo -u nio /opt/nio/bin/scheduler -unblock <ID>

Unblock command will turn conflict to an empty string. Use it with caution and in cases that a task has to be executed without waiting. Notice that execution of a day task of a specific source is blocked if there are pending/running tasks for this day of a smaller interval. This cannot be trespassed.

Re-trying failed tasks
------------------------

Get tasks's ID of a failed task and rerun it::

    sudo -u nio /opt/nio/bin/scheduler -reload-task <ID>

Rerunning a cubes task with role mrs_shard (save-shard-state in mrs_shard machine) will automatically schedule a cubes task with role mrs in the main mrs. Either bump this latter task in main mrs or rerun cubes tasks in all mrs shard machines.
Rerun of a unit cubes tasks will not schedule automatic the hour cubes task nor the day cubes task. They should be rerun manually if needed.


Rerun all failed tasks for a specific time range.

Provide a valid source, from/to unix timestamps and all failed tasks will run in the following order: unit, hour, day. Execute command in broker, mrs_shards (if any), mrs and dws in this order. In ncore and edge analytics servers failed tasks are auto-retried for a 4h periods for most of the sources.::

    sudo -u nio /opt/nio/bin/scheduler -rerun-failed-source <source> -from-timestamp $(date -d '2021-09-20 00:00:00' +"%s") -to-timestamp $(date -d '2021-09-20 23:30:00' +"%s")

Add ``-dry-run`` to log ids of failed tasks but not rerun them.

Dropping tasks
--------------

Get tasks's ID and drop it, or write more ids separated by whitespace::

    sudo -u nio /opt/nio/bin/scheduler -drop <ID>




