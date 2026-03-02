==============
Scheduler KPIs
==============

SNMP
====

There are a number of SNMP-tracked kpi values for scheduler operation.

Broker KPIs
-----------

`.1.3.6.1.4.1.35454.1.1.1.1026.30`:

Copy success rate counter for broker machines. Measures percentage of succesful copies to the broker machine from those started in the previous 30 minute interval (so, invoked at 11:12 it will report for 10:30-11:00). It's meant to be queried every 30 minutes (e.g. at xx:25, xx:55) on broker.

`.1.3.6.1.4.1.35454.1.1.1.1026.31`:

Broker counter of copies that took more than 40% (configurable) of their interval (e.g. a unit copy taking more than 30*0.4=12 minutes) during the previous round 30 minute interval. It's meant to be queried every 30 minutes (e.g. at xx:25, xx:55) on broker.

MRS KPIs
--------

`.1.3.6.1.4.1.35454.1.1.1.1026.32`:

Counts percentage of succesful unit flows cubes since midnight. Increasing with a midnight reset. Should be run on mrs.

`.1.3.6.1.4.1.35454.1.1.1.1026.33`:

Counts percentage of succesful unit http cubes since midnight. Increasing with a midnight reset. Should be run on mrs.

`.1.3.6.1.4.1.35454.1.1.1.1026.34`:

Counts percentage of succesful hour usage cubes since midnight. Increasing with a midnight reset. Should be run on mrs.

Scheduler lag
=============

The command `/opt/nio/bin/scheduler -lag` retuns the age (in seconds) of the oldest queued task in the tasks table.

.. note::
  Note: In DNA workloads, producing the daily report (which happens late at night after the daily pass is done) has priority.  This means that reported lag can be high on early Monday's or the 1st of the month, as the weekly and monthly tasks wait for the daily report to finish. This is expected. To verify that this is the cause of lag on the morning of those days, you can check the list of tasks for the oldest waiting task. Note that even in this case, the lag should normally not exceed 10 hours.
