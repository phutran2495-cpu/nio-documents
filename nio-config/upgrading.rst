Upgrading to the new per-customer config RPMs
=============================================

This guide lists the steps to upgrade a customer from the old RPM schema (pre 01/2022) and nio-maps-scopes-<customer> RPM to the new nio-config-<customer> RPM.

What's being upgraded and why?
------------------------------

The old ``nio-maps-scopes-<customer>`` (per-customer) and nio-maps-scopes (global) RPMs are deprecated. As of January 2021 they are replaced by a single nio-config-<customer> RPM per customer.

So, The packages:

- ``nio-maps-scopes.x86_64``
- ``nio-maps-scopes-<customer>.x86_64``

that had to be installed before to add per customer scopes and other configuration, are now consolidated to a single (for each customer) rpms:

- ``nio-config-<customer>``

The new rpm includes both data customer files and the runtime scripts that were previously included inside ``nio-maps-scopes`` package.

Note that the ``nio-config-<customer>`` rpm now declares that it:

::

   Provides: nio-config-customer

capability, as renamed from [STRIKEOUT:``nio-maps-scopes-customer``]

To ensure that both old and new scopes/config RPMs are not installed together,  ``nio-maps-scopes`` packages will be marked as conflicts inside the new ``nio-config-<customer>`` rpm.

::

   Conflicts: nio-maps-scopes
   Conflicts: nio-maps-scopes-<customer>

Upgrade process
---------------

1. Remove the deprecated ``nio-maps-scopes`` packages from each customer machine (but keep installed maps/scopes/config files):

::

   # Replace <version> & <customer> placeholders accordingly.

   # List any maps-scopes file already installed
   rpm -ql nio-maps-scopes-<version>.x86_64 > nio-maps-scopes.files
   rpm -ql nio-maps-scopes-<customer>-<version>.x86_64 > nio-maps-scopes-customer.files

   # Remove deprecated maps-scopes package (both customer-speicifc and global) but keep the files
   rpm -e --justdb nio-maps-scopes-<version>.x86_64 nio-maps-scopes-<customer>-<version>.x86_64

   # Check package has been succesfully removed
   rpm -q nio-maps-scopes-<version>.x86_64
   rpm -q nio-maps-scopes-<customer>-<version>.x86_64

   # Ensure that the files were not removed
   ls -l $(<nio-maps-scopes.files)
   ls -l $(<nio-maps-scopes-customer.files)

2. Install ``nio-config-<customer>`` rpm.

Proceed installing the new rpm. The installation process will overwrite the files listed in step 1.

::

   sudo yum install nio-config-<customer>-<version>.x86_64.rpm
