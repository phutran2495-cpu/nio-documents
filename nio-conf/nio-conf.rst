.. _nio_conf:

====
CONF
====

Nio-conf is the nio configuration management backend that powers nio-web's Settings page and the conf-edit and conf command line tools.

Key Concepts
<<<<<<<<<<<<

*nio-conf*: the backend library that manages Nio DNA configuration

*conf-edit*: A command line interface to nio-conf that presents the configuration tree as individual lines of paths.

*conf*: A command line interface to nio-conf that provides access to basic functionality, and can write and read the configuration tree as JSON.

*configuration tree*: a JSON-like tree structure of available configuration options.

*conf template*: a template file that gets filled in with values from the configuration tree and saved as a configuration file. Nio-conf templates are written in the Cheetah template syntax, but the final output can be in any target format (JSON, INI, crontab, nginx.conf, etc.). The template writer is responsible for producing valid output for the desired target format.

*apply*: apply the current configuration tree values to the templates, validating and rendering them, saving them to the appropriate target files, and restarting any affected services.

*attach*: stage a file identified by a symbolic name (file_key) to nio-conf's temporary file storage area.

*session*: each nio-conf configuration output gets a session id. This is used to associate temporarily attached files with the current nio-web Settings or cli nio-conf editing session.

Operation
<<<<<<<<<

Nio-conf manages (a) a JSON tree of configuration keys and values, (b) a number of files, (c) a number of configuration file templates.

The configuration tree
======================

Imagine a tree structure with configuration keys and values such as: ::

  {
    "an_entry": 55,
    "another_entry": "foo",
    "yet_another": [1,2,3],
    "a_nested_entry": {
      "second_level_key": "bar"
    }
  }

The command: ``conf show`` will print the whole tree in JSON format (so, exactly as is above).

One or more entries from the tree can be referenced in one of the configuration **templates** managed by nio-conf, either to drive some decision logic (e.g. whether to run a command or not) or to be rendered to the target configuration file associated with a template.

Here's an example template, showcasing some of the available options:

The template
============

Assume we've just added a nio service called "foo", that requires some configuration to operate. The foo service developers have made it expect a INI style configuration file in /etc/opt/nio/foo.ini.

In the Nio system, every configuration file required has a matching nio-conf template that produces it based on the values on the global configuration tree. Such templates are kept in the conf-templates directory of the nio-conf repo, have the ".tmpl" extension, and are written in the Cheetah template language.

Let's create a nio-conf template for our service, and save it in ``conf-templates/foo.ini.tmpl``::

  #set global $update_file = '/etc/opt/nio/foo.ini'

  optionA = $an_entry
  optionB = $a_nested_entry.second_level_key
  optionC = 100

Our template uses 2 entries from the configuration tree (``an_entry`` and ``a_nested_entry.second_level_key``) to set 2 of the foo service's configuration options, and sets a third option to the hardcoded value 100.

When the user clicks "Apply" in the Settings UI or runs "conf apply" or "conf-edit x=y" in the cli, nio-conf fills in each template with the values in its configuration tree, and saves each rendered configuration file to the path defined in the "$update_file" directive inside each template.

In our case, the template specifies ``#set global $update_file = '/etc/opt/nio/foo.ini'``, so the result of the rendered template will be saved there.

Note that nio-conf only updates the target configuration file (the "update_file") if the rendered template has changed from its previous state (that is, if any key referenced for output inside the template has changed value).

E.g. if we change the "an_entry" value from 55 to 20, then the ``foo.ini.tmpl`` example template above would be regenerated and saved to where the "update_file" instruction in the template says (``/etc/opt/nio/foo.ini``), and the target file would look like::

  optionA = 20
  optionB = bar
  optionC = 100


.. note::
  All templates are placed in directory /opt/nio/share/conf-templates.d/ and shipped with nio-conf-templates rpm.


Template directives
===================

In addition to the update_file directive (which specifies where the target path for the configuration file is), there are a number of additional directives. These include:

.. csv-table::
  :header: "Directive", "Description", "Example value"

  "update_file", "The destination where to save the rendered template file", "/var/opt/foo.ini"
  "affected_services", "Services affected by the template. Configuration is a dictionary with the service name as key and whether it should be enabled as a value. The logic for whether it should be enabled might depend on the value of another nio-conf entry or be True (always enabled) or False (always disabled). Nio-conf on apply will start a service that should be enabled, stop a service that should be disabled, and restart a service whose configuration has just been changed.", "{'foo': True}"
  "pre_service_cmd", "A shell command to run iff the affected service's configuration has been changed, before nio-conf restarts it", "/opt/nio/bin/niorpc foo reload"
  "post_service_cmd", "A shell command to run iff the affected service's configuration has been changed, after nio-conf restarts it", "/opt/nio/bin/niorpc foo reload"
  "post_service_cmd", "A shell command to run after nio-conf restarts it whether it's configuration has changed or not.", "/opt/nio/bin/niorpc foo reload"
  "source_file", "A symbolic name (key) to use when referring to a file", "company_logo"
  "remove_leading_blank_lines", "A directive to tell whether to remove leading blank lines of template output", "True"

Here's our example template with a ``post_service_cmd`` directive::

  #set global $affected_services = {'foo': True}
  #set global $update_file = '/etc/opt/nio/foo.ini'
  #set global $post_service_cmd = '/opt/nio/bin/niorpc foo reload'

  optionA = $an_entry
  optionB = $a_nested_entry.second_level_key
  optionC = 100


Any commands in post_cmd would be run after the update, and the services mentioned in affected_services would be restarted.

.. note::
  nio-conf keeps a log file with detailed information about configuration activity at ``/var/opt/nio/log/conf.log``.

Default values
==============

Default values for available keys are listed in the ``defaults.tmpl`` template, next to the path of the key.

Default values for a key are only applied the first time a nio-conf-templates RPM with that f is installed or updated on a machine.

Afterwards, the local value for the key in the machine is always respected (which is either the first default value it saw, or some manually changed by ops value).

In other words, changes to a default value for a key in defaults.json only apply to new installs AND machines updated from a version before the key was added to defaults.json.

Example:

nio-conf-templates RPM version v55 adds key "nio.foo" with default 1.

nio-conf-templates RPM version v60 later changes the default for "nio.foo" to 2.

The first time a machine gets the RPM version v55 or any version > v55 with default as N, it saves the local value for "nio.foo" as 1.

The ops then can explicitly change the local value (e.g. with  ``conf-edit nio.foo=2`` if they wish.

Any machine that has an RPM version between v55 to v59 installed, will have nio.foo = 1 and it will keep that value even after it is updated to v60 and above

Any machine that is newly installed with a version from v60 and above, will have nio.foo = 2.

Any machine that had a version from v54 or earlier and then jumps directly to version v60 or later (without ever having the versions v55 to v59), will also have analytics.foo = 2.

In general, any updated default in nio-conf-templates for "nio.foo" will be ignored by machines that have already initialized that field.

Nio-conf Command Line tools
<<<<<<<<<<<<<<<<<<<<<<<<<<<

Nio-conf offers a number of tools for configuration management on the command line:

/opt/nio/bin/conf
=================

General tool to show / apply whole configuration trees, attach files, and more.

Usefull commands:

``conf show`` prints the whole configuration tree as JSON.

``conf apply < file.json`` applies the values in the configuration tree found in the file.json file.

``conf attach-apply <file_key> /path/to/file`` adds the "file" to the nio-conf's temporary file holding zone with the "file_key" symbolic name. There must be a corresponding template that handles the "file_key" symbolic name in order for nio-conf to move the file to it's final destination.

E.g. a symbolic file key like 'company_logo', might have a corresponding template that looks like::

  #set global $source_file = 'company_logo'
  #set global $update_file = '/var/opt/nio/images/logo.jpg'

When conf apply is run, this template will take the file attached to the nio-conf storage as "company_logo" and will copy it to the /var/opt/nio/images/logo.jpg path.

conf-show options
-----------------

Available flags are

Show all or part of the configuration::

    conf [OPTIONS] show

Show contents of the file stored in the configuration's PATH::

    conf [OPTIONS] [--session SESSION] show-file KEY

Attach a file to be saved with a session. Session is the value of the _session key in the output of a previous show command::

    conf [OPTIONS] --session SESSION attach KEY < STDIN

Attach a file immediately to the existing configuration::

    conf [OPTIONS] attach-apply KEY < STDIN

Validate, save, and handle affected services for the configuration from STDIN::

    conf [OPTIONS] apply < STDIN

Validate and save the configuration from STDIN, ignoring affected services::

    conf [OPTIONS] save < STDIN

Re-applies the current configuration::

    conf [OPTIONS] regenerate

Backup the current configuration::

    conf [OPTIONS] backup

Commit changes without applying::

    conf [OPTIONS] commit

Revert to previous backup::

    conf [OPTIONS] revert

Import the specified configuration file::

    conf [OPTIONS] import FILE

Export configuration to the specified file::

    conf [OPTIONS] export FILE


/opt/nio/bin/conf-edit
======================

Handy conf client for editing individual configuration entries as materialized paths (useful for working with UNIX tools such as grep or bash scripts).

Given a configuration tree like::

  {
    "an_entry": 55,
    "another_entry": "foo",
    "yet_another": [1,2,3],
    "a_nested_entry": {
      "second_level_key": "bar"
    }
  }

``conf-edit -l`` (l for list), will print it like::

  an_entry=55
  another_entry="foo"
  yet_another.0=1
  yet_another.1=2
  yet_another.2=3
  a_nested_entry.second_level_key="bar"

You can then use the regular ``grep`` and other UNIX tools to filter and examine it.

conf-edit options
-----------------

Available flags are

Set configuration a.b with VALUE::

  conf-edit a.b=VALUE
      {"a": {"b": OLD, ...}, ...} ->
      {"a": {"b": VALUE, ...}, ...}

Append VALUE to configuration list a.b:::

  conf-edit a.b+=VALUE
      {"a": {"b": [1, 2], ...}, ...} ->
      {"a": {"b": [1, 2, VALUE], ...}, ...}

Remove VALUE from configuration list a.b::

  conf-edit a.b-=VALUE
      {"a": {"b": [1, 2, VALUE], ...}, ...} ->
      {"a": {"b": [1, 2], ...}, ...}

Remove values in {"c": VALUE1, "d": VALUE2} from configuration list a.b::

  conf-edit a.b-={"c": VALUE1, "d": VALUE2}
      {"a": {"b": [{"c": VALUE1, "d": VALUE2, "e": VALUE3}, ...], ...}, ...} ->
      {"a": {"b": [{"e": VALUE3}, ...], ...}, ...}

Update dictionary keys in configuration list a.b with values {"c": VALUE1, "d": VALUE2}::

  conf-edit a.b^={"c": VALUE1, "d": VALUE2}
      {"a": {"b": [{"c": OLD1, "d": OLD2, "e": OLD3}, ...], ...}, ...} ->
      {"a": {"b": [{"c": VALUE1, "d": VALUE2, "e": OLD3}, ...], ...}, ...}

Update dictionary values in configuration list a.b containing {"c": VALUE1} with value {"d": VALUE2}::

  conf-edit ={"c": VALUE1} a.b^={"d": VALUE2}
      {"a": {"b": [{"c": VALUE1, "d": OLD1}, {"c": VALUE3, "d": VALUE4}, ...], ...}, ...} ->
      {"a": {"b": [{"c": VALUE1, "d": VALUE2}, {"c": VALUE3, "d": VALUE4}, ...], ...}, ...}


.. note::
  List items with no entries (which would be shown as [] in the conf show output or JSON configuration tree) are not printed the conf-edit list view (as there's no .0 item to show).

``conf-edit an_entry=12`` will update the an_entry key with the new value (12).

.. note::
  String values passed to conf-edit need to be valid JSON strings - which means that a value like ``="foo"`` is not valid, because the shell (bash) will strip away the quotes (and ``foo`` alone is not a JSON string). To preserve the quotes pass strings to conf-edit like so: ``='"foo"'``.

conf-edit has several more command line flags and options to edit specific list entries, add or remove items to lists or maps in the configuration tree, and so on.

/opt/nio/bin/conf_sync.sh
=============================

Syncs the MRS or conf_syncer configuration to the machines in the nio.machines list.

Configuration items can be classified in three different categories regarding their syncability:

1) Attached files (binary files like customer logos or files like segments) handled by nio-conf, are all synced to every host in the nio.machines list.

2) Keys whitelisted in the remote_schema.py file in the nio-conf repository are synced to every host in the nio.machines list.

3) Keys not mentioned in the remote_schema.py file in the nio-conf repository are *NOT* synced. This class of keys are either only needed at the MRS, or need to be set independently at every individual machine (e.g. the SKU key).

If conf_sync.sh fails to talk to some host, fails to sync the files, or fails to apply the configuration to one or more hosts, it provides a listing of the issues found.

Implementation-wise conf_sync.sh calls the same nio-api sync endpoint that the nio-web Settings page calls to sync configuration to the various hosts in the nio.machines list.

.. note::
  By default conf_syncer is empty string and MRS machine is used by api for syncing configuration. Use conf-edit to set nio.api.conf_syncer variable.

.. note::
  conf_sync.sh should only be run from the MRS machine or conf_syncer.


/opt/nio/bin/conf-sync-check
=============================

Checks the sync status between MRS and the other machines listed in the nio.machines list.

Supplementary information
<<<<<<<<<<<<<<<<<<<<<<<<<

Affected services restart logic
===============================

This tables presents the decision tree nio-conf uses to determine whether to restart a service or not:

  +-----------------+----------+--------------+-----------+
  |SHOULD_BE_ENABLED|IS_ENABLED|CONFIG_CHANGED|ACTION     |
  +=================+==========+==============+===========+
  |        N        |    N     |      N       |    --     |
  +-----------------+----------+--------------+-----------+
  |        N        |    N     |      Y       |    --     |
  +-----------------+----------+--------------+-----------+
  |        N        |    Y     |      N       |   STOP    |
  +-----------------+----------+--------------+-----------+
  |        N        |    Y     |      Y       |   STOP    |
  +-----------------+----------+--------------+-----------+
  |        Y        |    N     |      N       |  RESTART  |
  +-----------------+----------+--------------+-----------+
  |        Y        |    N     |      Y       |  RESTART  |
  +-----------------+----------+--------------+-----------+
  |        Y        |    Y     |      N       |    --     |
  +-----------------+----------+--------------+-----------+
  |        Y        |    Y     |      Y       |CONDRESTART|
  +-----------------+----------+--------------+-----------+

