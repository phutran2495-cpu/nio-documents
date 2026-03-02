=====
CUBES
=====


What is cubes
==============

Cubes is a high performance tool for aggregating data. It is useful when you need to aggregate terabytes of data at the speed of your RAID array on a machine with lots of cores and RAM. The aggregations are somewhat configurable using a JSON file.

The recommended way of developing a data processing feature is to think how you can reduce the volume of your input data using ``cubes``. With a single pass over the data ``cubes`` can produce a large number of aggregations (summaries). These summaries can be post-processed for additional flexibility.


Running cubes
=============

Cubes is installed under ``/opt/nio/bin/cubes``. This document assumes that you have it in your ``PATH``. If not, replace ``cubes`` with ``/opt/nio/bin/cubes`` in the examples.

The basic ``cubes`` usage is::

   cubes --source CONFIG_FILE

Some options can be specified both on the command line and in the config file, the command line options override the value in the config file. For example, you can run cubes on specific input files using::

   cubes --source CONFIG_FILE INPUT_FILES

Command line parameters::

  --source=FILE                  Config file
  -o, --output-prefix=DIR        Prepend to all output paths
  --cubes-from=GLOB              Include additional cubes
  -w, --workers=NUM              Number of csv parsing threads
  -b, --buckets=STRING           Number/percent of threads allocated for shards
  -m, --map-loaders=NUM          Number of threads for map loading
  --timestamp=TIMESTAMP          Timestamp
  --io-buffer-size=NUM           Sharder file-read IO buffer size
  --shard-buffer-size=NUM        Sharder work buffer size
  --mem-stats                    Print memory summary usage per cube
  --schema-from=FILE             Schema definitions
  --only-read                    Only read the input data without any further processing
  --output-to-stdout             Redirect all output streams to stdout
  --test-noop-shards             Shards just recycle buffers without processing
  --list                         Display loaded cubes and exit
  --save-merged-state=DIR        Merged state files saved to this directory
  --load-merged-state=DIR        Merged state files loaded from this directory
  --blacklist-from=GLOB          Files containing the blacklisted cube names, one per line
  --segment-multimap-type=NUM    Type of segment multimap to use (default 0 - imsi only, 1 - user only, other - all)

The ``--buckets`` command line option accepts a numerical string. If the numerical string ends with the ``%`` character then the number specifies the percent of cores to use for bucket threads, otherwise it will use the number of threads specified for this option. For example: ``--buckets 44.4%`` means that it will use 44.4% from the total cores of the machine for bucket threads, in case of a 88 cores machine this will be 40 threads, for a 224 cores machine this will be 100.

Config file options
===================

The config file is a JSON file and contains descriptions for:

   - list of input files
   - input file schema
   - aggregations
   - the number of threads to use for parallelism
   - other options

Example config file::

    {
        "columns": [
            {
                "name": "user",
                "type": "string"
            },
            {
                "name": "application",
                "type": "string"
            },
            {
                "name": "volume",
                "type": "uint64"
            }
        ],
        "has_header": true,
        "user_column": "user",
        "unclassified_user": "unclassified",
        ...
    }

The list under the "*columns*" key describes the input file schema. Each column description must have two properties, a name and a type. Currently the ``string``, ``ip``, ``uint8``, ``uint16``, ``uint32``, ``uint64`` and ``double`` types are supported.

The ``uint32``, ``uint16`` and ``uint8`` types are parsed and stored internally as ``uint64``.

The ``ip`` type is parsed and stored internally as ``string``.

The ``double`` type is partially supported, the values are truncated and stored internally as ``uint64``. This feature is intended to be used in cases where cubes outputs are chained and the first output creates a ``double`` type column as a result of a computed summary. Rather than error out in the second run, provide limited support.


.. note:: Full support for ``double`` type for input columns can be implemented on request.

.. note:: The top-level ``buckets`` option supports both the legacy json integer and the new json string format which is similar with the ``--buckets`` command line option, see above.

Input files
===========

Cubes supports two input file formats: CSV and JSONLOG.

The top-level ``use_schema`` option must be set accordingly:

  - when the input is JSONLOG, set ``"use_schema": true``
  - when the input is CSV, set ``"use_schema": false``

The input files can be plain text or LZ4 compressed.

When the input file names are specified in the ``cubes`` config file, the file name can include ``strftime()`` conversion specifiers for date and time, just like the output filename, as well as wildcards::

    {
        "input_files": "/var/opt/nio/feeds/nio/report-%Y%m/search_query_%Y%m*_*.csv",
        ...
    }

.. note:: It is useful to combine output filenames with date-time information in one pass file with matching input files in another pass file to form pipelines of cubes passes. For example, a pass that is scheduled to run every hour can aggregate raw input files, for example to keep a list of distinct users, while a pass that runs every day uses the outputs of all the hourly passes to compute the distinct users seen in in a day, as well as saves another output file with the list of distinct users of the day to be used for computing a weekly number. This is much more efficient than processing all the raw files of a day or even worse of an entire week.

The following time intervals are supported in the ``input_files`` alongside ``strftime()`` conversion specifiers:

- %interval5m
    Represent the 5 minute interval number extracted from the input timestamp. Minutes from 00 to 04 corresponds to interval 1, minutes from 05 to 09 corresponds to interval 2 and so on. This can be present in output file names also, ``filename``.

- %interval30m
    Represent the 30 minute interval number calculated from the timestamp (from command line or config). Minutes from 00 to 29 correspond to interval 1 and minutes from 30 to 59 correspond to interval 2. This can be present in output file names also, ``filename``.

- [interval5m]
    Represent all minutes that belong to the extracted 5 minutes interval from the input timestamp. For example, if the input timestamp is at minute 7 then all files that belong to interval 2 will be considered, from 05 to 09.

- [interval30m]
    Represent all minutes that belong to the extracted 30 minute interval. For example if the input timestamp is at minute 7 then all files that belong to the first interval will be considered, from 00 to 29.

When multiple input files are processed, each file can have a different schema, as long as the columns used in summaries are present.

The input file must include a user column which is by default the column with name *"user"*. This can be controlled using the *"user_column"* option.  The value of the user column is used to split the file into pieces that are processed in parallel. In practice, there is often a null value for the user, such as when the user is unclassified. This causes an imbalance when splitting the file. To address this, the null values are distributed equally among the processing threads and are ignored when counting distinct users. The default null value is "" (empty string). This can be controlled using the *"unclassified_user"* option.

The lines from the input files are tokenized and unescaped so that extra escape characters for quotes and backslashes are removed from the tokenized values.

CSV file format
---------------

The file starts with an optional header line specifying the schema. The rest of the lines hold comma separated values.

The header line has the following format:

.. code-block:: c

   #user:string,application:string,volume:uint64

By default ``cubes`` expects the first line to be a header line, and will skip the line entirely. To change the defaults, use:

  - ``"has_header": true`` to read the first line, instead of skipping it

  - ``"use_header": true`` to use the schema specified by the header line

A set of assumptions are made for performance reasons:

   - if a csv line contains more columns than what the header defines, the extra columns will be ignored
   - if a csv line contains less columns than what the header defines, the missing columns will be replaced with empty strings (these then will be converted to zeroes if the columns are of numeric type)


JSONLOG file format
-------------------

Raw log file, the lines look like this::

   [1536919956,1,"string",123]

The first column is a timestamp, the second column is a schema id, and the rest are data.

The schema id is used to locate the schema in a schema file which contains a list of schemas. By default, ``cubes`` will use the schema file ``"/opt/nio/share/etc/schema.json"``. The *"schema_from"* option can be used to specify a different schema file.

A set of assumptions are made for performance reasons:

   - the schema id of the first record is considered as the schema for all records in that file
   - if there is a mismatch between the expected schema id and the received one, these records will be ignored and marked as "line parse errors"
   - if a record contains more columns than what the schema defines, the extra columns will be ignored
   - if a record contains less columns than what the schema defines, the missing columns will be replaced with empty strings (these then will be converted to zeroes if the columns are of numeric type)


Output files
============

By default, the path of the output CSV file for a cube is formed using the cube's *"name"* attribute with the .csv extension appended and placed in the current directory. It is possible to override this using the *"filename"* attribute. The filename can contain conversion specifiers as used by the ``strftime()`` function. These are expanded using the timestamp provided on the command line with the ``--timestamp`` option or in the ``cubes`` config.
::

    {
        "name": "search_query",
        "filename": "/var/opt/nio/feeds/nio/report-%Y%m/search_query_%Y%m%d_%H%M.csv",
        "dimensions": [
            ...
        ]
    }

By default the output file will have a header line which consists of the column names separated by commas like::

    user,imsi,msisdn


Hide output header
------------------

Set ``"no_output_header": true`` to produce output files without the header line. This is useful when there is a pipeline where the ``cubes`` output is post-processed by an external program. Widely used external programs such Linux ``sort`` cannot ignore headers.

Typed output header
-------------------

To save the column type too, set ``"typed_output_header": true``. The output header will have the format:

.. code-block:: c

    #user:string,application:string,volume:uint64

This option can be set either at the top level in the config file, or in the ``cubes`` section or for each cube individually.

Output to stdout
----------------

This feature can be enabled either with the ``--output-to-stdout`` command line option or with the ``output_to_stdout`` json configuration attribute. When this mode is enabled the output from each cube will be sent to stdout, without header and each line will be prepended with the cube name, for example:

::

    cube1:::column1,column2,column3
    cube2:::column1,column2
    cube1:::column1,column2,column3
    cube3:::column1
    cube2:::column1,column2
            ...


Cubes
=====

Aggregations are specified using cubes.


Example::


    {
        ...
        "cubes_from": "additional_cubes/*.json",
        "cubes": [
            {
                "name": "cube_1",
                "dimensions": [
                    ...
                ],
                "summaries": [
                    ...
                ]
            },
            {
                "name": "cube_2",
                "dimensions": [
                    ...
                ],
                "summaries": [
                    ...
                ]
            },
            ...
        ],
        ...
    }


.. note:: Because ``cubes`` is usually invoked on very large files, it supports computing multiple aggregations with a single pass over the data. This is much faster than running it once for every cube. To facilitate this use, the top-level *"cubes_from"* attribute can specify a file pattern. All matching files are loaded, ``cubes`` expects each file to contain a JSON array with *"cubes"* objects.


Each cube will generate an output file based on the name of the cube with columns specified by the *"dimensions"* and *"summaries"* sections of the cube. The *"dimensions"* section specifies the input columns that are preserved in the output and the *"summaries"* section specifies new columns in the output and how to compute them based on the input columns. This can be illustrated with an example. Suppose the input files look like this:

======= ======
fruit   weight
======= ======
Apples     1
Oranges    3
Lemons     2
Lemons     8
Apples     1
======= ======

If we run cubes with the following config file::

    {
        "columns": [
            {
                "name": "fruit",
                "type": "string"
            },
            {
                "name": "weight",
                "type": "uint64"
            }
        ],
        "cubes": [
            {
                "name": "totals",
                "dimensions": [
                    {
                        "name": "fruit"
                    }
                ],
                "summaries": [
                    {
                        "name": "total_weight",
                        "column": "weight",
                        "type": "sum"
                   }
                ]
            }
        ],
        ...
    }

We will get the output file *"totals.csv"* in the current directory with the following contents:


======== ============
fruit    total_weight
======== ============
Apples      2
Oranges    3
Lemons     10
======== ============


In order to rename the output column names that are preserved from the input file we can use the *"output_name"* in the *"dimensions"* section for each column::

    {
        ...
        "dimensions": [
            {
                "name": "user",
                "output_name": "output_user"
            },
            {
                "name": "website",
                "output_name: "output_website"
            }
        ]
        ...
    }


The usage of the *"output_name"* is optional. If it's missing, the column name from the input file will be used.



.. note:: The dimension columns must be of type *"string"* and must come before any value columns in the input files

Summaries
=========

The aggregated columns in the output file of a cube are described in the *"summaries"* section of a cube. The *"summaries"* section can also be a top level JSON object, in which case it will be used for all cubes which have no *"summaries"* section. In case a cube has local *"summaries"* these will overwrite the top level *"summaries"*.

Summaries have the following form::

    {
        ...
        "summaries": [
            {
                "name": "some_name",
                "column": "some_input_column",
                "hide": false,
                "type": "sum",
                "filters": [
                    ...
                ]
            },
            ...
        ],
        ...
    }


The *"name"* of the summary is used to name the output column. The *"column"* attribute specifies which input column is used to compute the summary. Any summary can be suppressed from appearing in the output file using the ``"hide": true`` option. The *"type"* attribute specifies how the summary is computed. Several summary types exist and more will be added in the future. The existing types are described next.

Summaries that have the *"filters"* parameter present will be executed only if the input line satisfies all `filter <Filters_>`__ conditions specified in the summary.

Sum
---

The simplest summary type is *"sum"*. It sums the values of the input column specified in *"column"* attribute. The *"column"* attribute must refer to an input column of type *"uint64"*. This summary type is illustrated in the earlier example.

Count
-----

A summary of type *"count"* counts the input rows that are encountered for a dimension array projection.


Mean
----

A summary of type *"mean"* computes the arithmetic mean of the input column specified in the *"column"* attribute. The *"column"* attribute must refer to an input column of type *"uint64"* and the mean value is also computed as an integer. The earlier example can be expanded to also compute a summary of type *"mean"*::

    {
        "columns": [
            {
                "name": "fruit",
                "type": "string"
            },
            {
                "name": "weight",
                "type": "uint64"
            }
        ],
        "cubes": [
            {
                "name": "totals",
                "dimensions": [
                    {
                        "name": "fruit"
                    }
                ],
                "summaries": [
                    {
                        "name": "total_weight",
                        "column": "weight",
                        "type": "sum"
                    },
                    {
                        "name": "mean_weight",
                        "column": "weight",
                        "type": "mean"
                    }
                ]
          }
        ],
        ...
    }


This will produce the following file:

======== ============ ===========
fruit    total_weight mean_weight
======== ============ ===========
Apples    2           1
Oranges   3           3
Lemons   10           5
======== ============ ===========

The summary of type `mean <Mean_>`__ and `mean double <Mean Double_>`__ ignores 0 values for legacy reasons. This can be controlled by the *"exclude_zero"* optional parameter:

::

    {
        ...
        "summaries": [
            {
                "name": "mean_weight",
                "column": "weight",
                "type": "mean",
                "params": {
                    "exclude_zero": false
                }
            }
        ],
        ...
    }

If *"exclude_zero"* parameter is false then the zero values will be considered in mean computing, if it is true then the zero values will be ignored in mean calculations. The default value is true.

Mean Double
-----------

Similar with the `mean <Mean_>`__ summary the only difference is that the mean result is computed and represented using double precision floating point.

For an input file:

===== ======
user  value
===== ======
a      10
c       3
a      10
b       1
c       4
a      30
b       2
a      30
c       4
===== ======

Using a config file with mean double summary like:

::

    {
        ...
        "summaries": [
            {
                "name": "mean_integer",
                "column": "value",
                "type": "mean"
            },
            {
                "name": "mean_double",
                "column": "value",
                "type": "mean_double",
                "precision": 3
            }
        ],
        ...
    }

The result will be:

===== ============ ============
user  mean_integer mean_double
===== ============ ============
c           3          3.667
a          20         20.000
b           1          1.500
===== ============ ============

The optional *"precision"* attribute can be used to format the value when writing it to the output file. In this example *"mean_double"* is formatted to contain 3 digits after the decimal point. If the precision is not specified in the summary the default value of 6 will be used.

Computed
--------

A summary of type *"computed"* is calculated from the final values of other summaries using an **RPN** expression. The final result, as well as all intermediate results are represented using double precision floating point.

::

    {
        ...
        "summaries": [
            {
                "name": "average_of_a_and_b",
                "type": "computed",
                "column": "summary_a sumary_b + 2 /"
            },
            {
                "name": "summary_a",
                "precision": 2,
                ...
            },
            {
                "name": "summary_b",
                "hide": true,
                ...
            },
            ...
        ],
        ...
    }


==============  ===================================================================
Operator        Description
==============  ===================================================================
*STRING*        Push the value of the named summary to the stack
``+``           Pop two operands and push their sum
``-``           Pop two operands and push their difference ("a b -" is infix a - b)
``*``           Pop two operands and push their product
``/``           Pop two operands and push their ratio ("a b /" is infix a / b)
*NUMBER*        Push the numeric constant to the stack
*.div_or_zero*  Just like / but returns zero if the denominator is zero
==============  ===================================================================

The optional *"precision"* attribute can be used to format the value when printing it into the output file. In this example *"summary_a"* is formatted to contain 2 digits after the decimal point.

.. note:: The **RPN** expression is limited to 32 tokens.

.. note:: The **RPN** expression may refer to another computed summary by name, but the value will be truncated to a uint64. To avoid this, you can repeat the calculation instead of referring to the other summary.


Percentile
----------

Percentile is a measure used in statistics, indicating the value below which a given percentage of observations in a group of observations fall. For example, the 95\ :sup:`th` percentile is the value below which 95% of the observations may be found.

A common application of percentiles is the latency measurement. Usually it’s better to disregard the top 5% of latency peaks (95\ :sup:`th` percentile) as they represent the worst cases. The reason this statistic is so useful in measuring quantities like latency, is that in practice, provides very accurate results.

::

    {
        "columns": [
            {
                "name": "user",
                "type": "string"
            },
            {
                "name": "server_latency",
                "type": "uint64"
            }
        ],
        "cubes": [
            {
                "name": "latency",
                "dimensions": [
                    {
                        "name": "user"
                    }
                ],
                "summaries": [
                    {
                        "name": "95_latency",
                        "column": "server_latency",
                        "type": "percentile",
                        "params": {
                            "percentile": 95
                        }
                    }
                ]
            }
        ]
    }


The optional *"params"* subsection is used to configure the sampling frequency or the percentile number that we want to compute:

   - percentile (values 0 to 100)


Assuming a **sorted** array *X* with *N* elements, in order to find the value below which belongs in the *P/100* of observations, we have to compute first the index *n* of the array. Index *n* is given by the following formula:

.. image:: n_index1.png
   :scale: 50%

Since *n* is calculated, the value that represents the *P*\ :sup:`th` percentile is *X[n]*.

Since sequential samples tend to be strongly correlated, it's possible to define a sampling frequency and store for example *1/10* of the original samples.


Unique users
------------

One of the most expensive aggregations is computing the number of distinct users. This is achieved using a summary type of *"unique_users"*. This summary should be done on the "user_column" configured for the pass, which defaults to the column named "user".

.. note:: The *"unique_users"* summary can be abused to count distinct values per user. If the *"user_column"* is part of the dimensions of a cube, a *"unique_users"* summary with a *"column"* attribute other than *"user_column"* counts the distinct values of that column per user. For example, this is used to count the distinct devices per user.


The unclassified user is not counted as a distinct user. The value defaults to an empty string and can be configured using the top-level *"unclassified_user"* option in the ``cubes`` config file.

.. note:: For performance reasons, the summary type *"unique_users"* uses approximate counting. It will provide an exact count for up to 16384 users per summary row but after that it will count with an approximate granularity of 16 users.


Exact users
-----------

Sometimes it is desirable to count users exactly, for example, to check the accuracy of the probabilistic counting. The summary type *"exact_users"* can be used for this. The usage is identical with *"unique_users"*.


Bit Or
------

As the name suggests, the *"bit_or"* summary type merges all values of the column using a bit-wise or.

Bit Count
---------

The *"bit_count"* summary type is like *"bit_or"* but at the end of the aggregation, the number of set bits is output in decimal.

.. note:: *"bit_count"* is used to count user activity. The fields *activity_map0, activity_map1* and *activity_map2* in the aggregated flow logs are used as bitmaps providing a total of 192 bits per row, of which 180 bits are used to represent every 10s intervals within the 30 minute period of the log file. For every 10s interval that falls between the start and end of any flow described by record, the bit corresponding to the interval is set. This allows calculating the seconds of activity at the flow level with 10s granularity for any combination of records by adding *"bit_count"* summaries for the cube corresponding to the combinations required. The three *"bit_count"* summaries, one for each bitmap field, can be added using a computed summary.

Min
---

The *"min"* summary type computes the minimum value of the input column specified in the *"column"* atribute. The *"column"* attribute must refer to an input column of type *"uint64"*.

Max
---

The *"max"* summary type computes the maximum value of the input column specified in the *"column"* atribute. The *"column"* attribute must refer to an input column of type *"uint64"*.


Filters
=======

It is possible to skip certain input lines based on filters applied to input columns.


Single value
------------

The *"column"* attribute specifies the name of the input column to match, and the *"value"* attribute specifies the value to match against.

Filters list inside a cube object::

    {
        "cubes": [
            {
                "name": "skype_only",
                "filters": [
                    {
                        "column": "application",
                        "type": "eq",
                        "value": "Skype"
                    }
                ]
            }
        ],
        ...
    }


The following filter types are supported for matching a single value:

   =========== =========== ========================================================
   Filter type Column type Description
   =========== =========== ========================================================
   eq          string      string equality
   ne          string      string inequality
   gt          uint64      input column is greater than value interpreted as uint64
   lt          uint64      input column is less than value interpreted as uint64
   prefix      string      input column starts with value
   suffix      string      input column ends with value
   contains    string      input column contains value
   =========== =========== ========================================================

Multiple filters per dimension
------------------------------

In case there are defined multiple filters that refer to the same dimension, cubes will automatically group those filters.

Filters list inside a cube object:
 ::

   "filters": [
          {
              "column": "weight",
              "type": "gt",
              "value": "3"
          },
          {
              "column": "weight",
              "type": "lt",
              "value": "10"
          },
          {
              "column": "fruit",
              "type": "eq",
              "value": "apple"
          },
   ],
   ...


In the above example, we want to keep apples with weight between  3 and 10 (3 and 10 are not included).

A logical AND is applied between all filters, so a line to be kept for processing, it must match all filters.

In the future will be the possibility to apply more complex logical operations between different filters / dimensions for further customisation.


Multiple values from external files
-----------------------------------

Multiple filter values can be loaded from external files.

Filters list inside a cube object
::

    "filters": [
        {
            "column": "application",
            "type": "eq",
            "values_from": "/etc/opt/nio/cubes/conf/activity_applications.txt"
        }
    ],
    ...

The *"values_from"* attribute can specify a file pattern and all values from the existing files will be loaded.

=========== =========== ==================================================================
Filter type Column type Description
=========== =========== ==================================================================
eq          string      input column matches any of the lines in the external files
ne          string      input column does not match any of the lines in the external files
=========== =========== ==================================================================

Lexicographical ranges
----------------------

Matching lexicographical ranges is supported using filter of type *"range"*. The matching is inclusive.

Filters list inside a cube object::

    "filters": [
        {
            "column": "application",
            "type": "range",
            "range_from": "test000",
            "range_to": "test010"
        }
    ],
    ...

.. note:: Lexicographical ranges can be used for matching MSISDN or IMSI ranges

Per `summary <Summaries_>`__ filtering can be used for counting users that have a certain range of data volume using only one cube, for example:

Input file:

===== ======
user  volume
===== ======
A      10
B      20
C      30
D      40
E      50
F      60
G      70
H      80
I      90
===== ======

Config file:

::

    {
        ...
        "summaries": [
            {
                "column": "user",
                "name": "low_usage",
                "type": "exact_users",
                "filters": [
                    {
                        "column": "volume",
                        "type": "lt",
                        "value": "70"
                    }
                ]
            },
            {
                "column": "user",
                "name": "mid_usage",
                "type": "exact_users",
                "filters": [
                    {
                        "column": "volume",
                        "type": "gt",
                        "value": "39"
                    },
                    {
                        "column": "volume",
                        "type": "lt",
                        "value": "85"
                     }
                ]
            },
            {
                "column": "user",
                "name": "high_usage",
                "type": "exact_users",
                "filters": [
                    {
                        "column": "volume",
                        "type": "gt",
                        "value": "84"
                    }
                ]
            }
        ]
        ...
    }

Output file:

========= ========= ==========
low_usage mid_usage high_usage
========= ========= ==========
6             5         1
========= ========= ==========

Thresholds
==========

.. note:: The results of cubes runs are often inserted into a database. But the output file of a cube may be prohibitively huge for a database to handle, while at the same time we may be interested only in rows with substantial values. Thresholds can be used in this case to keep the database size manageable.

Output rows can be filtered before saving them to a file using thresholds on summarised columns. A row is suppressed if the value of the summary named in the *"column"* attribute is below the integer threshold value in the *"min"* attribute. A max threshold can be added to cubes if requested.

Thresholds list inside a cube object::


    "thresholds": [
        {
            "column": "users",
            "min": 10
        },
        {
            "column": "volume",
            "min": 10000
        },
        ...
    ],

Constant or timestamp column
============================

It is possible to add a column to the output file containing a constant string by using a *"prepend"* object inside a cube object. The *"value"* attribute can include a time format to use that is expanded using the timestamp passed to ``cubes`` (either with the ``--timestamp`` command line option or the ``timestamp`` option in the config)::

    {
        "name": "some_cube",
        "dimensions": [
            ...
        ],
        "prepend": {
            "name": "timestamp",
            "value": "%Y/%m/%d"
        },
        ...
    }

Mapped keys
===========

A column can be projected to a smaller set of keys using a map file to create a new column that can be used in cubes and output files. This is specified using a top-level "mapped_keys" list of objects. The default map type is the JSON map.

JSON maps
---------

Example config::

    {
        "mapped_keys": [
            {
                "default": "unclassified",
                "source": "msisdn",
                "name": "segment",
                "map": "/etc/opt/nio/ncore/segmentmap.json"
            },
            {
                "default": "unclassified",
                "source": "location",
                "name": "city",
                "map": "/etc/opt/nio/ncore/cellmap.json",
                "multimap_limit": 2
            },
            ...
        ],
    ...
    }

The map file uses the JSON format and contains a list of objects containing the tuples used for the mapping.

An example map file for ``cellmap.json``::


    [
        {
            "location": "345343343",
            "city": "Jakarta",
            "pois": [34, 23, 212, 452, 313],
            ...
        },
        {
            "location": "94534555",
            "city": "Bandung",
            "pois": [145],
            ...
        },
        ...
    ]

One to many mapping is also supported, which means that one key can have multiple values stored as an array in the JSON map file. If a key is specified multiple times in the map file, all unique values associated with it will be loaded. In this case a column will be projected to multiple rows (one for each unique value from the loaded array). Loading of multiple values for a key can be limited with the *"multimap_limit"* parameter. Default value of *"multimap_limit"* parameter is 0 and it means that all values will be loaded for a key.

.. note:: The same map file can be used for multiple mapped keys that share a source column.

When the map file has different column names for ``name`` and ``source`` output and input columns, we can use the ``map_source`` and ``map_to`` attributes to specify the override values for source and name to be loaded from the map file. For example when extracting map values from the ``poi2cell.json`` map file::

        {
            "name": "poi",
            "source": "location",
            "map_to": "pois",
            "map_source": "cgi",
            "default": "unclassified",
            "map_type": "json",
            "map": "/etc/opt/nio/ncore/poi2cell.json"
        }


Segment maps
------------

To use it, specify ``"map_type": "segments"``. The map files contain one value or a numeric range per line. The numeric range start and stop number delimiter is the **minus** character. These values are mapped to a string extracted from the name of the map file, the string starts after the first **underscore** and ends before the first **dot** character after the underscore.

Segment maps have segment multimap type option that can be specified trough an environment variable ``NIO_CUBES_SEGMENT_MULTIMAP_TYPE`` or through the command line argument ``--segment-multimap-type``. This specifies the enabled source column for one-to-many maps loading in the case when a ``mapped_keys`` section loads map files with overlapping ranges or values.

The values for segment multimap type are:

   - **0** is the default and this enables only the ``"source": "imsi"`` to support one-to-many mapping, the rest of the columns are limited to one mapping in case of overlapping ranges.
   - **1** enables only the ``"source": "user"`` to support one-to-many mapping.
   - Any other value will enable all source columns to support one-to-many mapping.

The environment variable will override the command line option. All segment multimap types will obey the *"multimap_limit"* parameter.


Example config for a segment map::

    {
        ...
        "mapped_keys": [
            {
                "default": "unclassified",
                "source": "imsi",
                "name": "segment_imsi",
                "map_type": "segments",
                "map": "segment_*.imsi.txt",
                "multimap_limit": 0
            }
        ],
        ...
   }

Example segment map file (called for example ``segment_a.imsi.txt``)::

   2
   3-5
   10

This example will map the values 2, 3, 4, 5, 10 from the ``imsi`` column to a string value ``a``.

.. note:: Segment map ranges are limited to 10 million.


Timestamp
=========

The top level *"timestamp"* attribute can be used to specify the time used during the filename expansion. The value must be given as integer and specifies the Unix time. This attribute can be overridden using the command line ``--timestamp`` parameter.


State files
===========

To assist calculating aggregations over data that becomes available over a longer period of time, the ``"state_file"`` option can be used. Run ``cubes`` as soon as part of the input data becomes available. Instead writing out the result of the aggregations into a CSV file, dump the internal state of ``cubes`` into "state files", and as more input data becomes available, run ``cubes`` again to "resume" the previous run and process the new data.

This option can be combined with ``"no_output": true`` to avoid saving the partial results into a CSV.

.. note:: The blacklisted cubes loaded from the ``--blacklist-from`` command line option are saved to state header through the ``"blacklisted_cubes"`` json array attribute. In further calls, once we have a state file, the ``--blacklist-from`` command line option is disabled and the saved json array is used instead.

Stateless cubes
---------------

In order to allow state and stateless cubes to run in the same pass the ``stateless_cubes`` and ``stateless_cubes_from`` json attributes were added which definitions are similar with the existing ``cubes`` and ``cubes_from`` attributes and are only enabled when the ``state_file`` attribute is present in the config file. The stateless cubes are using separate memory for summaries and unique user counting and this memory is not saved in the state files.


Merged state
============

In order to support large input data volume, in a scalable way, the merged state mode was introduced. Input data is split between multiple machines based on the user column; each user related data appears only on a machine that will do the aggregations and merging of his users, and then it will save the merged state to file. The main cubes machine will load all merged states from all machines (copied over to a main directory) and will do another merging step on all cubes and then it will write the results. The ``--save-merged-state`` and ``--load-merged-state`` command line options are used for this feature.


Threads
=======

The number of map loading threads can be specified using the top level ``"map_loaders"`` attribute and can be overridden using the command line ``--map_loaders`` or ``-m`` option.

The number of CSV reader threads can be specified using the top level ``"workers"`` attribute and can be overridden using the command line ``--workers`` or ``-w`` option. Each thread will process (read, lz4 decompress if needed and split into lines) one input file. Using multiple worker threads means that we will process multiple input files in parallel.

The number of processing threads can be specified using the top level ``"buckets"`` attribute and can be overridden using the command line ``--buckets`` or ``-b`` option. This can be specified as an integer or as a floating point percent of the total cores online in the machine. See the ``--buckets`` command line option description from `Running cubes <Running cubes_>`__. These threads will run all the cubes loaded from configuration on each input line that comes from the reader threads. Once the input processing is done, these threads will do the merging of summaries and then the writing of the output files.


Stats
=====

At the end of the run cubes will display the statistics for this run. For example::

 2020-03-17 22:12:37 INFO unit/flows/00_imsi.caller.json: msgtype=PERF component=analytics.cubes operation=unit/flows/00_imsi.caller.json: Finished w=2 b=100 dur=821 volume=224672 MB in_dur=717.3 xput=313 MB/s reader_u_pcpu=84 reader_s_pcpu=6 aggr_u_pcpu=97 aggr_dur=680.0

Where::

 w              - number of reader threads
 b              - number of aggregation threads
 dur            - total duration, in seconds
 volume         - input files volume, in MB
 in_dur         - the total time that took to process the input files, in seconds; usually this is also the maximum duration of the aggregation threads
 xput           - input process rate, in MB/seconds
 reader_u_pcpu  - average reader threads user cpu usage, in percents
 reader_s_pcpu  - average reader threads system cpu usage, in percents
 aggr_u_pcpu    - average aggregation threads user cpu usage, in percents
 aggr_dur       - average time of aggregation duration, in seconds, calculated over b threads

If we are running in verbose mode with the ``NIO_LOG_LEVEL=default:verbose`` defined we will obtain even more detailed statistics at the end of the run::

 2020-03-17 22:12:37 INFO unit/flows/00_imsi.caller.json: msgtype=PERF component=analytics.cubes operation=unit/flows/00_imsi.caller.json: Finished w=2 b=100 dur=821 volume=224672 MB in_dur=717.3 xput=313 MB/s reader_u_pcpu=84 reader_s_pcpu=6 aggr_u_pcpu=97 aggr_dur=680.0
 2020-03-17 22:12:37 VERB unit/flows/00_imsi.caller.json: Total time 820.7 sec
 2020-03-17 22:12:37 VERB unit/flows/00_imsi.caller.json: Setup time 5.4 sec
 2020-03-17 22:12:37 VERB unit/flows/00_imsi.caller.json: State load time 0.0 sec
 2020-03-17 22:12:37 VERB unit/flows/00_imsi.caller.json: Input time 717.3 sec
 2020-03-17 22:12:37 VERB unit/flows/00_imsi.caller.json: Merge time 78.7 sec
 2020-03-17 22:12:37 VERB unit/flows/00_imsi.caller.json: State dump time 0.0 sec
 2020-03-17 22:12:37 VERB unit/flows/00_imsi.caller.json: Output time 18.4 sec

Benchmarks
==========

The nio-cubes repository contains several benchmarks. Each is in a separate directory in the ``benchmarks`` subdirectory. Each benchmark has 2 parts:

  - a config file for the input generator
  - one or more config files for ``cubes``

.. highlight:: none

A benchmark can be run with ``benchmarks/run.sh <directory_name>`` in the build directory. This run script can be called with ``make`` by using predefined ``make`` targets. Running ``make benchmarks`` will print the list of targets::


    benchmark_basic_csv          - 40 cubes with various summaries on 10 GB of CSV input
    benchmark_basic_jsonlog      - 40 cubes with various summaries on 10 GB of JSONLOG input
    benchmark_basic_lz4          - 40 cubes with various summaries on 10 GB of LZ4 compressed input
    benchmark_cubes_scaling      - 10/20/40/80 cubes on 10 shards
    benchmark_map_loading        - stress test map file loading
    benchmark_shards_scaling     - 30 cubes on 10/20/30/40/50/60/70/80 shards
    benchmark_state_file_loading - load/save state file for 20 GB of input

For ex. run ``make benchmark_shards_scaling`` in the build directory on the remote machine or ``rbuild -B benchmark_shards_scaling`` from the local machine. The ``cubes`` log is printed to the console and also appended to ``benchmarks/shards_scaling.txt`` for this example. Cubes prints the relevant metrics. For more detail about individual benchmarks, each directory has a ``readme.txt``.

When a benchmark is run, first the input file(s) are generated and then a cubes pass is run for every cubes config in the directory. Make sure to run the benchmarks on a machine with plenty of free space since the input is generated on the spot, and it can be tens of GB.

.. note:: The benchmarks are not copied into the RPM.


Benchmark results
-----------------

These results are obtained by running the benchmarks on ``1.5.654`` version of nio-cubes in ``devserver-ro-1`` using the SSD for storage:

- basic csv::

    2019-06-06 10:58:51 INFO config.dimensions.json: msgtype=PERF component=analytics.cubes operation=config.dimensions.json: Dumped CSV summaries in 0.9 sec (987 MB/sec)
    2019-06-06 10:58:51 INFO config.dimensions.json: msgtype=PERF component=analytics.cubes operation=config.dimensions.json: Finished w=4 b=8 dur=86 volume=10000 MB in_dur=83.7 xput=119 MB/s parse_u_pcpu=2 parse_s_pcpu=0 aggr_u_pcpu=97 parse_dur=68.3 aggr_dur=77.1

    real    1m26.008s
    user    10m10.758s
    sys 0m23.189s
    2019-06-06 11:00:06 INFO config.summary_computed.json: msgtype=PERF component=analytics.cubes operation=config.summary_computed.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:00:06 INFO config.summary_computed.json: msgtype=PERF component=analytics.cubes operation=config.summary_computed.json: Finished w=4 b=8 dur=75 volume=10000 MB in_dur=74.6 xput=134 MB/s parse_u_pcpu=2 parse_s_pcpu=0 aggr_u_pcpu=99 parse_dur=62.2 aggr_dur=70.1

    real    1m14.825s
    user    9m22.544s
    sys 0m8.009s
    2019-06-06 11:01:27 INFO config.unique_users_sum.json: msgtype=PERF component=analytics.cubes operation=config.unique_users_sum.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:01:27 INFO config.unique_users_sum.json: msgtype=PERF component=analytics.cubes operation=config.unique_users_sum.json: Finished w=4 b=8 dur=81 volume=10000 MB in_dur=81.0 xput=123 MB/s parse_u_pcpu=3 parse_s_pcpu=0 aggr_u_pcpu=99 parse_dur=62.1 aggr_dur=69.9

    real    1m21.252s
    user    9m19.984s
    sys 0m9.642s

- basic jsonlog::

    2019-06-06 11:04:10 INFO config.dimensions.json: msgtype=PERF component=analytics.cubes operation=config.dimensions.json: Dumped CSV summaries in 1.0 sec (908 MB/sec)
    2019-06-06 11:04:10 INFO config.dimensions.json: msgtype=PERF component=analytics.cubes operation=config.dimensions.json: Finished w=4 b=8 dur=67 volume=10000 MB in_dur=64.9 xput=154 MB/s parse_u_pcpu=3 parse_s_pcpu=0 aggr_u_pcpu=97 parse_dur=53.3 aggr_dur=60.2

    real    1m7.816s
    user    7m59.880s
    sys 0m20.644s
    2019-06-06 11:05:13 INFO config.summary_computed.json: msgtype=PERF component=analytics.cubes operation=config.summary_computed.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:05:13 INFO config.summary_computed.json: msgtype=PERF component=analytics.cubes operation=config.summary_computed.json: Finished w=4 b=8 dur=63 volume=10000 MB in_dur=62.5 xput=160 MB/s parse_u_pcpu=3 parse_s_pcpu=0 aggr_u_pcpu=99 parse_dur=50.4 aggr_dur=57.2

    real    1m2.767s
    user    7m37.706s
    sys 0m9.340s
    2019-06-06 11:06:16 INFO config.unique_users_sum.json: msgtype=PERF component=analytics.cubes operation=config.unique_users_sum.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:06:16 INFO config.unique_users_sum.json: msgtype=PERF component=analytics.cubes operation=config.unique_users_sum.json: Finished w=4 b=8 dur=63 volume=10000 MB in_dur=63.2 xput=158 MB/s parse_u_pcpu=3 parse_s_pcpu=1 aggr_u_pcpu=99 parse_dur=49.2 aggr_dur=55.6

    real    1m3.365s
    user    7m25.194s
    sys 0m9.229s

- basic lz4::

    2019-06-06 11:08:47 INFO config.dimensions.json: msgtype=PERF component=analytics.cubes operation=config.dimensions.json: Dumped CSV summaries in 1.0 sec (896 MB/sec)
    2019-06-06 11:08:47 INFO config.dimensions.json: msgtype=PERF component=analytics.cubes operation=config.dimensions.json: Finished w=4 b=8 dur=83 volume=7862 MB in_dur=81.4 xput=97 MB/s parse_u_pcpu=2 parse_s_pcpu=0 aggr_u_pcpu=98 parse_dur=67.7 aggr_dur=76.9

    real    1m23.820s
    user    10m19.523s
    sys 0m18.042s
    2019-06-06 11:10:04 INFO config.summary_computed.json: msgtype=PERF component=analytics.cubes operation=config.summary_computed.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:10:04 INFO config.summary_computed.json: msgtype=PERF component=analytics.cubes operation=config.summary_computed.json: Finished w=4 b=8 dur=76 volume=7862 MB in_dur=76.0 xput=103 MB/s parse_u_pcpu=2 parse_s_pcpu=0 aggr_u_pcpu=99 parse_dur=62.4 aggr_dur=70.6

    real    1m16.232s
    user    9m32.751s
    sys 0m6.150s
    2019-06-06 11:11:15 INFO config.unique_users_sum.json: msgtype=PERF component=analytics.cubes operation=config.unique_users_sum.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:11:15 INFO config.unique_users_sum.json: msgtype=PERF component=analytics.cubes operation=config.unique_users_sum.json: Finished w=4 b=8 dur=71 volume=7862 MB in_dur=71.4 xput=110 MB/s parse_u_pcpu=2 parse_s_pcpu=0 aggr_u_pcpu=99 parse_dur=60.5 aggr_dur=68.3

    real    1m11.625s
    user    9m14.388s
    sys 0m5.932s

- cubes scaling::

    2019-06-06 11:13:23 INFO config.10_cubes.json: msgtype=PERF component=analytics.cubes operation=config.10_cubes.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:13:23 INFO config.10_cubes.json: msgtype=PERF component=analytics.cubes operation=config.10_cubes.json: Finished w=4 b=10 dur=57 volume=15000 MB in_dur=56.7 xput=265 MB/s parse_u_pcpu=12 parse_s_pcpu=1 aggr_u_pcpu=98 parse_dur=50.3 aggr_dur=54.4

    real    0m56.935s
    user    9m20.015s
    sys 0m13.968s
    2019-06-06 11:15:21 INFO config.20_cubes.json: msgtype=PERF component=analytics.cubes operation=config.20_cubes.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:15:21 INFO config.20_cubes.json: msgtype=PERF component=analytics.cubes operation=config.20_cubes.json: Finished w=4 b=10 dur=118 volume=15000 MB in_dur=118.2 xput=127 MB/s parse_u_pcpu=6 parse_s_pcpu=0 aggr_u_pcpu=99 parse_dur=104.6 aggr_dur=112.9

    real    1m58.499s
    user    19m5.591s
    sys 0m13.971s
    2019-06-06 11:21:17 INFO config.40_cubes.json: msgtype=PERF component=analytics.cubes operation=config.40_cubes.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:21:17 INFO config.40_cubes.json: msgtype=PERF component=analytics.cubes operation=config.40_cubes.json: Finished w=4 b=10 dur=355 volume=15000 MB in_dur=355.3 xput=42 MB/s parse_u_pcpu=2 parse_s_pcpu=0 aggr_u_pcpu=99 parse_dur=281.5 aggr_dur=304.4

    real    5m55.524s
    user    50m45.425s
    sys 0m14.975s
    2019-06-06 11:36:03 INFO config.80_cubes.json: msgtype=PERF component=analytics.cubes operation=config.80_cubes.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:36:03 INFO config.80_cubes.json: msgtype=PERF component=analytics.cubes operation=config.80_cubes.json: Finished w=4 b=10 dur=886 volume=15000 MB in_dur=886.0 xput=17 MB/s parse_u_pcpu=1 parse_s_pcpu=0 aggr_u_pcpu=100 parse_dur=709.3 aggr_dur=772.3

    real    14m46.295s
    user    128m52.699s
    sys 0m17.426s

- shards scaling::

    2019-06-06 11:39:21 INFO config.10_shards.json: msgtype=PERF component=analytics.cubes operation=config.10_shards.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:39:21 INFO config.10_shards.json: msgtype=PERF component=analytics.cubes operation=config.10_shards.json: Finished w=4 b=10 dur=113 volume=40000 MB in_dur=112.8 xput=355 MB/s parse_u_pcpu=6 parse_s_pcpu=0 aggr_u_pcpu=98 parse_dur=93.2 aggr_dur=96.6

    real    1m53.088s
    user    16m6.629s
    sys 0m25.349s
    2019-06-06 11:40:31 INFO config.20_shards.json: msgtype=PERF component=analytics.cubes operation=config.20_shards.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:40:31 INFO config.20_shards.json: msgtype=PERF component=analytics.cubes operation=config.20_shards.json: Finished w=4 b=20 dur=69 volume=40000 MB in_dur=68.8 xput=581 MB/s parse_u_pcpu=16 parse_s_pcpu=1 aggr_u_pcpu=97 parse_dur=53.2 aggr_dur=57.1

    real    1m9.417s
    user    19m5.827s
    sys 0m30.946s
    2019-06-06 11:41:25 INFO config.30_shards.json: msgtype=PERF component=analytics.cubes operation=config.30_shards.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:41:25 INFO config.30_shards.json: msgtype=PERF component=analytics.cubes operation=config.30_shards.json: Finished w=4 b=30 dur=54 volume=40000 MB in_dur=53.7 xput=746 MB/s parse_u_pcpu=29 parse_s_pcpu=3 aggr_u_pcpu=97 parse_dur=38.5 aggr_dur=43.0

    real    0m54.436s
    user    21m28.477s
    sys 0m37.025s
    2019-06-06 11:42:08 INFO config.40_shards.json: msgtype=PERF component=analytics.cubes operation=config.40_shards.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:42:08 INFO config.40_shards.json: msgtype=PERF component=analytics.cubes operation=config.40_shards.json: Finished w=4 b=40 dur=42 volume=40000 MB in_dur=42.0 xput=953 MB/s parse_u_pcpu=36 parse_s_pcpu=6 aggr_u_pcpu=94 parse_dur=32.0 aggr_dur=36.7

    real    0m43.089s
    user    23m40.039s
    sys 0m34.781s
    2019-06-06 11:42:51 INFO config.50_shards.json: msgtype=PERF component=analytics.cubes operation=config.50_shards.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:42:51 INFO config.50_shards.json: msgtype=PERF component=analytics.cubes operation=config.50_shards.json: Finished w=5 b=50 dur=42 volume=40000 MB in_dur=42.2 xput=948 MB/s parse_u_pcpu=32 parse_s_pcpu=7 aggr_u_pcpu=76 parse_dur=29.0 aggr_dur=36.3

    real    0m43.836s
    user    23m48.900s
    sys 0m39.504s
    2019-06-06 11:43:34 INFO config.60_shards.json: msgtype=PERF component=analytics.cubes operation=config.60_shards.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:43:34 INFO config.60_shards.json: msgtype=PERF component=analytics.cubes operation=config.60_shards.json: Finished w=6 b=60 dur=41 volume=40000 MB in_dur=40.9 xput=977 MB/s parse_u_pcpu=24 parse_s_pcpu=9 aggr_u_pcpu=63 parse_dur=33.5 aggr_dur=36.3

    real    0m43.144s
    user    23m36.939s
    sys 0m46.522s
    2019-06-06 11:44:16 INFO config.70_shards.json: msgtype=PERF component=analytics.cubes operation=config.70_shards.json: Dumped CSV summaries in 0.0 sec (0 MB/sec)
    2019-06-06 11:44:16 INFO config.70_shards.json: msgtype=PERF component=analytics.cubes operation=config.70_shards.json: Finished w=7 b=70 dur=40 volume=40000 MB in_dur=40.2 xput=994 MB/s parse_u_pcpu=19 parse_s_pcpu=8 aggr_u_pcpu=53 parse_dur=36.5 aggr_dur=37.2

    real    0m42.887s
    user    23m54.468s
    sys 0m42.994s
    2019-06-06 11:44:57 INFO config.80_shards.json: msgtype=PERF component=analytics.cubes operation=config.80_shards.json: Dumped CSV summaries in 0.1 sec (0 MB/sec)
    2019-06-06 11:44:57 INFO config.80_shards.json: msgtype=PERF component=analytics.cubes operation=config.80_shards.json: Finished w=8 b=80 dur=39 volume=40000 MB in_dur=38.4 xput=1043 MB/s parse_u_pcpu=14 parse_s_pcpu=8 aggr_u_pcpu=47 parse_dur=36.9 aggr_dur=37.2

    real    0m41.427s
    user    23m48.044s
    sys 0m43.700s

- map loading::

    2019-06-06 11:48:00 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json cube=result summary_mem_size=158295856
    2019-06-06 11:48:00 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json summary_memory_size=158295856
    2019-06-06 11:48:00 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json users_mem_size=240960
    2019-06-06 11:48:01 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json: Dumped CSV summaries in 0.3 sec (1067 MB/sec)
    2019-06-06 11:48:01 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json: Finished w=4 b=40 dur=11 volume=100 MB in_dur=0.7 xput=137 MB/s parse_u_pcpu=0 parse_s_pcpu=0 aggr_u_pcpu=0 parse_dur=0.0 aggr_dur=0.0

    real    0m13.592s
    user    0m35.872s
    sys 0m5.589s

- state file loading::

    2019-06-06 11:49:54 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json cube=nio_poi_application summary_mem_size=7318393808
    2019-06-06 11:49:54 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json summary_memory_size=7318393808
    2019-06-06 11:49:54 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json users_mem_size=3052656856
    2019-06-06 11:49:54 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json: Dumped state in 3.7 sec (6224 MB/sec)
    2019-06-06 11:49:54 INFO config.json: msgtype=PERF component=analytics.cubes operation=config.json: Finished w=4 b=40 dur=74 volume=20000 MB in_dur=70.3 xput=284 MB/s parse_u_pcpu=24 parse_s_pcpu=3 aggr_u_pcpu=89 parse_dur=52.1 aggr_dur=69.1

    real    1m19.012s
    user    43m6.839s
    sys 3m34.906s

Roadmap
========

This section lists the new features that may/will be implemented in the near future:

   - switch config file format from JSON to YAML in order to support embedding lua scripting and comments
   - lua filter on output (can supersede threshold filters)
   - lua filter on input and summaries (can be used instead of input/summary filters)
   - lua computed output column (can supersede the RPN calculation with more complex formulas using lua scripting)
   - computed input column that can be added to each input line
   - more flexible output column order, can use a list of output columns in any order, currently this is fixed to: optional prepend, dimensions, metrics
   - doxygen support
