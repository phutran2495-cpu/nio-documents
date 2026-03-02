
============
Introduction
============

Scheduler is Mobileum's ETL management tool. It powers the nio-analytics pipeline, and it's responsibilities include copying files between machines, schedulling aggregations, and running tasks related to the ETL cycle, such as report generation and database maintainance.

.. _scheduler-key-concepts:

Key Concepts
<<<<<<<<<<<<

*scheduler*: The program that implements Mobileum's ETL workflow. It's the successor of the "task" program that existed prior to release 1.7 and maintains the same architecture and command-line flags.

*task*: A specific ETL action to be performed. Tasks entries are added in the **tasks** table (in the namesake database), where they are queued for execution. Each task is represented as a row in the tasks table. After a task is executed (or times out), the associated information along with the execution status (success or not) is moved to the tasks-audit table.

*action*: One of a set of available things to perform when executing a task. A "copy" action copies files, a "cubes" action runs cubes.sh to perform aggregation for a specific source/interval/timestamp, and so on. Consult the actions table for more information.

*source*: A symbolic name to differentiate between different kinds of data (with different origin and/or schemas). Source names can be abstract (e.g. "flows", "usage"), refer to all/some of the dimensions of the data (e.g. "user.rat", "imsi.tethered_device.tethering_device"), or refer to a specific use/origin of the data. Sources don't always correspond one to one with a speficic schema (as defined in schema.json). E.g. the "alerts" source bundles multiple invididual nlive sources  (e.g. "alerts" source bundles together multiple nlive souces used for the alerts service aggregations, "custom_feeds" source refers to data used for custom feeds).

*interval*: A symbolic name for the period that the task concerns. Since scheduler is mainly used to schedule aggregations of timestamped data, the interval defines the time span of the data to be aggregated. Supported intervals are: 1m, 5m, unit (alias for 30m), hour, day, week, month.

*timestamp*: The timestamp that defines the start of the interval that a task concerns. When creating new tasks via -import flags, the timestamp is a UNIX (UTC) timestamp.

*conflict*: A string (usually including a source name and date/time information) that tasks can be tagged with. Only a single task with a specific conflict string will be executed at any time. E.g. a conflict like "cubesflows" might be added to any unit cubes task, so that not two unit cubes can be executed together. Conflicts are used to restrict load (to avoid running multiple heavy tasks together) but also to manage cross-task dependencies (e.g. to avoid having an end-of-day task execute until the unit/hour etc tasks it depends on for the same day have been completed).

*cubes.sh*: A script that runs an ETL pipeline for a specific source, interval, and timestamp (e.g. the unit flows for 2020-04-03 12:30)

*cube (the program)*: A C program taking a a configuration file (JSON) and a data file (in CSV or JSON-per-line format, optionally compressed) defined in said file, and producing one or more aggreggeated output files.

*cube (the config)*: A specific aggregation a single input and a single output file. Defined in JSON formatted files that might hold one or more such definitions.

*cube (the aggregation)*: A specific aggregation using a single input and a single output file as executed by the cube program.

*role*: a symbolic name for the responsibilities a machine has. E.g. a machine with the ncore role runs the traffic analysis engine. A machine might have one or more or even all available roles.

*ncore (machine role)*: aka "probe", the role assigned to machines that run the ncore program (Mobileum's traffic analysis engine) and emit raw data. A customer setup can have 1 or 100s of such machines.

*aggregate (machine role)*: role assigned to machines setup to get raw logs from the probe machine, run aggregate service, and save them to disk as flows/http source files.

*nlive (machine role)*: role assigned to machines that run the nlive service. Those get various sources from ncore machines, aggregate them in 1m files (mostly), and save them to disk to be read by API or to be transfered to the MRS for further aggregation.

*broker (machine role)*: role assigned to machines that copy files from ncore/nlive/aggregate machines to machines that do further processing aggregation.

*mrs-shard (machine role)*: role assigned to machines that get sharded flows and http (atm) log files from "aggregate" machine roles (via broker machines), aggregate them, and send them to the mrs for final merging.

*mrs (machine role)*: The machine that runs the aggregated-shard data merges and final aggregations, that include data from all ncore (via aggregate machines) and nlive machines. Atm, MRS machines also run the UI and Analytics database.

*sharding*: splitting heavy logs (currently flows and http) into smaller files with non-overlapping user info. The smaller files (aka "shards") are then distributed to a number of sharding machines, which aggregate them and forward them to the mrs machine for the final merging.

*shard (file)*: One of the sub-files a larger file has been split into when sharding is enabled. See **sharding**.

*merging*: merging all the aggregated output from shard machines, to produce the final aggregated result (that covers the entirety of the initial log).

*waiting (task)*: A task is in "waiting" mode when it needs a specific threshold count in order to start running, and it's below it. E.g. a cubes task for flows needs Count == num of aggregate machines in order to run.

*pending (task)*: A task is in "pending" mode when it's ready to be executed (e.g. because it has filled its threshold Count or doesn't have one), and it waits to be picked for execution.

*blocked (task)*: A task is in "blocked" mode when it's ready to be executed (similar to a "pending" task), but there's another file already running with the same conflict string, so it has to wait until it finishes.

*running (task)*: A task is in "running" mode when it's action is currently executed. A running task has a non-zero pid, that it's the pid of the scheduler process that initiated it.


Scheduler Operation
<<<<<<<<<<<<<<<<<<<

The scheduler program is involved by cron at different intervals and with different flags (see: :ref:`Scheduler cron invocations per role <cron-invocations>` Scheduler cron invocations per role and :ref:`Scheduler flags <scheduler-flags>`).

Depending on the flag passed the scheduler will load new tasks to the queue for the interval specified by the flag, select and execute queued tasks, or perform cleanup operations (e.g. deleting tasks queued past their timeout).

During the course of running, the scheduler might also create new tasks (that is, add them to the task table). For example, after the scheduler has executed a copy task succesfully, it will add a cubes task (if certain conditions have been met), that, when run, will aggregate the copied source files.

Tasks (i.e. entries in the task database waiting to be executed) can be created in a number of ways:

(a) The scheduler itself when executed via a flag for an interval period (e.g. -unit, -daily) will read JSON files with lists of periodic tasks assigned to the machine role's, and create them as tasks.

(b) Certain scheduler task actions can create subsequent tasks when run (e.g. a ``copy`` action will create a ``cubes`` action when all the necessary files have been copied). This happens via logic hardcoded into the scheduler action's code.

(c) Certain task actions run external programs and script that might create subsequent tasks. E.g. the cubes action runs the cubes.sh script, which will run all .sh scripts in a specific folder, and some of those script will run scheduler with the -import flag to load new tasks.

(d) Periodically running scripts (like the notify_mrs_polling.sh script) will run scheduler with the -import flag to load new tasks when new source files become ready.

(e) Last, but not least, operators might run scheduler and add/stop/re-run/etc. tasks themselves.







