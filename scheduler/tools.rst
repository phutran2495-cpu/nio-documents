===============
Scheduler tools
===============

sharding-config-helper
======================

The sharding-config-helper program can help you setup a group of Nio DNA machines for sharding.

``--action show``: will show you a summary of the machines as currently setup, and their roles.

``--action validate``: will validate the current machines list (as set in nio-conf) with regards to correct sharding setup.

``--action auto-config``: will automatically setup the machines list for sharding, distributing shards equally. You will need to manually setup the machine roles for the (aggregates, brokers, mrs, and mrs_shard machines) before running it.


etl-check-summary
=================

The etl-check-summary program will give you a summary of the ETL progress for a specific period. It must be run on an MRS.

Required flags:

``--start``: the start of the interval to show results from. Must be a round hour date, in the form omf: YYYTMMDD-HH00 (e.g. 20210203-1200).

``--end``: the end of the interval to show results from. Must be a round hour date, in the form of: YYYTMMDD-HH00 (e.g. 20210203-1500).

Given those arguments, the program will print the status of each interval type (hour, unit, 5m, 1m) and source, based on the number of succesful vs expected executions of the ETL pipeline for that interval and source. Day and above progress reports are TBD.

Custom feeds sources
<<<<<<<<<<<<<<<<<<<<

Instructions for configuring extra custom feeds sources to be copied/scheduler via the scheduler (TBD)
