=========
Reference
=========

.. _scheduler-actions:

Scheduler Actions
=================

.. csv-table::
  :delim: ;
  :header: "Action";"Description";"Notes"

    "command";"Run a shell command";"The command is specified in the task's Arg field."
    "copy";"Copy a file from a host to yourself";"The origin host and filepath are specified in the task's Arg field."
    "cubes";"Run cubes.sh passing it the task's source, interval, role, and timestamp.";""
    "group";"Wait for a number of tasks to execute and then perform an action";"Currently only applies to scv sources"
    "preaggregate";"Run preaggregations on ncore machines";""
    "report";"Run end-of-day work (report generation, database vacuum)";""

.. _scheduler-flags:

Scheduler flags
===============

.. csv-table::
  :delim: ;
  :header: "Flag"; "Description"

    -run;Selected and execute tasks queued in the tasks table
    -clean;Delete queued tasks that have exceeded their timeout
    -1m;Run 1m tasks. Also runs 5m tasks at xx:x{5,0} (with optional wait offset)
    -unit;Load unit (30m) tasks meant for this machine's role(s)
    -hour;Load hourly tasks meant for this machine's role(s)
    -daily;Load daily tasks meant for this machine's role(s)
    -weekly;Load weekly tasks meant for this machine's role(s)
    -cleanaudit;Delete older tasks entries from the task-audit table
    -drop;Drop pending tasks specified by id
    -lag;Show age of older task (in seconds)
    -bump;Increment counter for pending tasks specified by id
    -unblock;Unblock queued tasks (take extra care with this)
    -list;List all queue tasks (running, waiting, and pending)
    -pretty-list;Same as -list, but with a nice tabular view
    -import;Import task from JSON string
    -import-broker;Import task from JSON string to Broker (or MRS if no broker)
    -import-mrs-dw;Import task from JSON string to MRS or DW (based on role)
    -cleanaudit;Clean old rows from tasks_audit table
    -list-audit;List tasks in the tasks_audit table (success, failed, all)
    -reload-task;Reload/Retry a task specified by id

Scheduler cron invocations per role
===================================
.. _cron-invocations:

.. csv-table::
  :delim: ;
  :header: "Role"; "Period"; "Flags"

    ALL;1m;-clean -run
    NCORE;30m;-unit
    NCORE;04:00 every day;-cleanaudit
    NLIVE;1m;-1m
    NLIVE;30m;-unit
    NLIVE;04:00 every day;-cleanaudit
    MRS;04:00 every day;-daily
    MRS;"05;00 every Monday";-weekly
    MRS;every 1st day of month at 05:01;-monthly


.. _task-fields:

Task fields
===========

**Id**: the serial id of the task's entry in the tasks table.

**Action**: defines what the task does (see :ref:`Scheduler Actions <scheduler-actions>`)

**Count**: is used for "copy" and "group" action tasks, and defines how many tasks with the same values of (action, source, interval, timestamp, role) have been performed. This is useful to know for example when we have received all copies for a source and are ready to run the aggregation for it (all copies received means task.Count == number of machines that produce the source). Count can be set to 0 for tasks not depending on thresholds or 1 for copy tasks.

**Source**: defines the data (source) that the task acts on.

**Timestamp**: the datetime of the start of the aggregation interval (UTC).

.. note::
  Note: when the task is shown via scheduler -list, it is shown in local (machine) time.

**Interval**: the period of aggregation associated with this task.

**Arg**: extra arguments to be used by the scheduler when executing the task. For copy tasks those are: hostname_of_origin:filename_to_copy, plus optional ``:isComplete`` (whether this is the final file that will be emitted for this source/interval/timestamp) and ``:isTarball`` (whether multiple files are packed inside a tarball).

**Pid**: is filled with the process id (pid) of the scheduler process executing the task upon execution.

**Created**: when the task has been added to the tasks table.

**Started**: when the task started executing.

**Conflict**: is a string (see :ref:`Key Concepts <scheduler-key-concepts>`) based on which other actions we don't want to coincide with our task when running (e.g. we don't want 2 daily cubes to run together). This is used both to reduce load, and to scheduler "dependent" tasks to only run when their dependencies have finished running.

**Role**: how the data (for copy and cubes tasks) is intended to be used (in shard or mrs merging mode).

**Status**: report status of a task, whether it is formatted as ``Running``, ``Failed``, ``Ready`` to be picked up for running, ``Waiting (timeout)`` with timeout in seconds, ``Blocked by (conflicts)``.

Scheduler import task example
=============================

Here's an example of a scheduler invocation to import a new task::

    /opt/nio/bin/task -import-broker '{
      "id":           0,
      "action":       "copy",
      "source":       "flows",
      "count":        0,
      "timestamp":    "${utc_date}",
      "interval":     "unit",
      "arg":          "$hostname:$FILE",
      "pid":          0,
      "created":      "0001-01-01T00:00:00Z",
      "started":      "0001-01-01T00:00:00Z",
      "conflict":     "copy:${hostname}",
      "role": "mrs"
    }'

Id can be left to 0 (it will be the serial id of the task's entry in the tasks table).

The so-called "timestamp" field is the UTC datetime string of the start of the aggregation interval. Format is: ``YYYY-MM-ddTHH:MM:SSZ`` ("Z" signifies the UTC aka Z(ULU) timezone).

Count can be set to 0 for tasks not depending on thresholds or 1 for copy tasks (see :ref:`Task fields <task-fields>`)

Pid is 0 (it will be filled with the process id of the scheduler executing the task).

Created and Started are also ignored (and traditionally passed as zeroed UTC dates), as they are filled by the scheduler when it actually saves the task info in the tasks table and when it executes it respectively.

Conflict is filled based on which other actions we don't want to coincide with our task when running (e.g. here we don't want 2 copies from the same hostname).

Role: how the source is supposed to be used (mrs_shard == to be aggregated as a shard, mrs = to be aggregated or merged at the mrs level). Applies to copy and cubes tasks.
