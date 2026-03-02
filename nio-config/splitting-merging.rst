Split large cellmap & poi json files
====================================

Along with the upgarde to the new nio-config-<customer> RPMs we handle also json files larger than 100MB.

Currently there's no size limitation on the customers repos and Gitlab,
but there's an eventual move to GitHub planned, which has a strict 100MB file limit.
And in order to make this compliant, we added the capability to split at rest and merge larger files on build)
there are a couple of bash scripts for splitting and merging on the terminal.


Source code is available inside `nio-config-global <https://hubris.niometrics.com/configs/nio-config-global/blob/master/scripts>`_ repo
under the ``scripts`` directory.

- ``split.sh``: Splits cellmap,pois json files larger than 100MB in smaller 80M parts

::

   split.sh <workdir> <customer_name>

   # <workdir>: is the full path to the nio-config-<customer> repo
   # <customer_name>: is the customer name

- ``merge.sh``: Merge cellmap, pois file parts to create the original  json files.

::

   merge.sh <workdir> <customer_name>

   # <workdir>: is the full path to the nio-config-<customer> repo
   # <customer_name>: is the customer name
  

You can split an original file before the PR to avoid commiting large files, 
and to merge smaller parts in your cloned repo to check the original files.

Requirements
~~~~~~~~~~~~

GNU utilities are required to execute the above scripts.

For macOS install:

::

  brew install coreutils findutils


Example
~~~~~~~

::

   # If you have cloned nio-config-* repos under the same parent directory
   $ ls /repos
     nio-config-global
     nio-config-pocket 
     ...

   $ cd /repos 

   # Merge script execution (use full path to the customer repo)
   $ nio-config-global/scripts/merge.sh /repos/nio-config-pocket pocket

   # Split script execution (use full path to the customer repo)
   $ nio-config-global/scripts/split.sh /repos/nio-config-pocket pocket

