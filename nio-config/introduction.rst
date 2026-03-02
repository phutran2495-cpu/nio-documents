Nio-config
==========

Description
-----------

Nio-config repositories manage centrally-stored per-customer configuration.

This includes location related configuration (scopes, location hierarchies, geojson, pois, etc.) as well as other types of infrequently-changed per customer configuration such as rating rules.

There is a nio-config-<customer> repo for each customer, and a common nio-config-global repo with sharec code and assets.

Structure of nio-config-<customer> repos::

    ├── README.md
    ├── artifacts
    ├── data/customer/<customer name>
    ├── load_locations.sh
    ├── locations_updater.sh
    ├── locations_migrate.sh
    ├── release
    └── src

Prerequisites
-------------

Clone the customer repo for the customer(s) you are interest in from GitLab.

To use certain tools and dev/ops scripts you'll also need to clone the global config repo into the same directory.

Customer data directory structure
---------------------------------

Here we keep the configuration for each customer's locations::

    data
    ├── customers
    │   ├── <customer name>


Global directory structure
--------------------------

Global directory holds the names, codes etc for different countries as well as their geojson data::

    data
    └── global
        ├── country_information.json
        └── geojson

For a customer, the data we keep are::

    data/customers/<customer name>
    ├── config
    │   ├── cellmap.json
    │   ├── scopemap.json
    │   ├── ...
    │   └── scopes.json
    ├── geojson
    │   ├── <scope1>
    │   ├── <scope2>
    │   └── ...


The scopes.json file is the main configuration concering location scopes.

It defines the meta data about the customer's country ("nation"), the scope hierarchy of the customer, and the customers nlive scope aggregations.

.. note::
    nation and cgi (cell) scopes are added by default at the top and bottom of "scopes".

An example scopes.json file::

    {
    "meta": {
      "nation": "Singapore",
      "default_coordinates": [6.1750, 106.8283],
      "root_is_point_scope": false
    },
    "scopes": [
      {
        "scope": "scope_3",
        "cli_key": "district",
        "cellmap_key": "district",
        "scope_name": "district",
        "geojson.deduce_polygon": false,
        "geojson.deduce_centroid": false,
        "point": true
      },
      {
        "scope": "site",
        "cli_key": "bts",
        "cellmap_key": "bts",
        "scope_name": "site",
        "point": true
      }
    ],
    "hierarchies": {
      "mapview": [
        {
          "scope_name": "district",
          "cluster": false
        },
        {
          "scope_name": "site",
          "cluster": false
        }
      ]
    }
  }


Here "mapview" is the hierarchy's name. Atm, a single hierarchy named "mapview" is the only hierarchy supported, but in the future a customer can potentially have more than one scope hierarchies.

When the customer's config RPM is built, a script is run to render a new locations list for the customer::

    ./locations_updater.sh --customer=<customer name>

This reads the scopes.json, cellmap.json, geojson, and scopemap.json for the customer, and prepares the JSON file that defines the API scope info.

After running the script, the new locations info, scopes.json and scopemap.json will be placed in the artifacts directory on a folder named after the current datetime. A symlink named "latest" will also be updated to point to the latest results::

    artifacts/
    └── customers
        ├── <customer name>
        │   ├── 20180220-161211
        │       ├── locations.json
        │       ├── scopes.json.json
        │       ├── 20180220-161211/scopesmap.json


The resulting locations.json is a single JSON file, stamped with the datetime and customer name that contains the locations hierarchy + geojson info for that customer.

This JSON file (produced at build-time) is used during RPM install to load the scopes on the customer's analytics db.

Update checklist
--------------------------

After updating, ncore, nlive and nio-api services must be restarted::

    sudo systemctl restart ncore.service
    sudo systemctl restart nio-api.service
    sudo systemctl restart nlive.service

It's left to the ops to determine the best time to restart the services after the update.

Customer files
==============

analytics_id_groups.json
------------------------

This file is used during RPM build time to define groups of key apps that get refferenced by the nlive_aggregations.json file.
The resulting RPM nlive_aggregations.json file contains the key app ids found in nalytics_id_groups.json.

It's also read by itself (at runtime) for enumeratons.

Apps must be listed with their app_analytics_id.

.. note::
    for customers with *copy.txt*, the nlive_aggregations.json must contain the fully enumerated list of apps, as the preprocessing of analytics_id_groups.json doesn't happen.


nlive_aggregations.json
-----------------------

Defines which aggregations nlive will perform.

When it comes to location scopes, it should only refer to location scopes in hardcoded_nlive_abstracts or hardcoded_nlive_named (see scopes.json entry)

(But it can also mention all kind of other dimensions, e.g. sgsn etc)

.. note::
    for customers with *copy.txt*, the nlive_aggregations.json must contain the fully enumerated list of apps, as the preprocessing of analytics_id_groups.json doesn't happen.

copy.txt
--------

Customers with copy.txt are a special case. For them, the nio-maps-scopes preprocessing doesn't happen,
and a number of files in data/customers/xxx/config/ are copied AS IS to the RPM. E.g. the scopemap.json file
is not generated for them, but copied (and must be present in their data/customers/xxx/config directory).

.. note::
    for customers with *copy.txt*, the nlive_aggregations.json must contain the fully enumerated list of apps, as the preprocessing of analytics_id_groups.json doesn't happen.

cellmap.json
------------

The full list of all customer base scope location (cgi's in telcos, could be something else in fixed customers),
with their details and the list of all parent scope locations each belongs to.

eventlog.json.maps.local
------------------------

Configures how nlive will produce historical logs for different scope_x scopes (filename of logfile, dimensions, rotation, etc).

m2m_whitelist.txt
-----------------

Machine to Machine, imsi range definition.
This subscriber's group is used at Roaming Analytics Business Managment workspace.

iot_whitelist.txt
-----------------

IoT, imsi ranges definition.
This subscriber's group is used at IoT workspace.

non-scopemap.json
-----------------

Configuration for non-location items like ip_groups and operator_groups.
This is combined with the location scope names in cellmap to create the final scopemap.

pois.json
---------

The list of the customers Points of Interest (POIs).

poi2cell.json
-------------

Association between a POI and one or more base locations (e.g. cgis in telcos)
Needed to be able to calculate aggrgeations for the POI.

rating_apps.json
----------------

List of apps to be used in Crisis Center workspace.

Apps must be listed with their app_analytics_id.

rating devices
--------------

List of devices to be used in Crisis Center workspace.

scopes.json
-----------

The location scopes of the customer.

snifraud_domains.json
---------------------

Lists of domains to be used in nlive to produce SNI fraud. The suffix list does as suffix match, while the exact list does an exact domain match.

scopes.json
===========

meta
----

The meta field keeps basic information about the customer maps setup::

    "meta": {
        "nation": "Singapore", -----> the country of the customer
        "default_coordinates": [6.175, 106.8283], -------> the center of the country
        "root_is_point_scope": true, --------> whether we have geojson for the top level scope (false) or not (true)
        "poi": true, -----------> whether we have POIs defined for the customer (e.g. pois.json file is not empty)
        "cluster_poi": false ---------> whether the UI should show POIs together (consult UI mapview team for value)
    },


scopes
------

The scopes field is a list of all active location scopes in the customer.

- scopemap_keys: how the scope is referenced in scopemap.json file
- cli_key: how the scope is referenced in nlive rpc queries
- scope_name: the primary name of the scope
- cellmap_key: how the scope is listed in cellmap.json
- analytics_key: how the scope is listed in analytics (db, etc)
- display_name: how the scope is shown in the UI

The desired goal is to kill most of the above and just use:

1) the scope_name (e.g. region) whenever we need a fixed user-friendly name in files,

2) a scope_x abstract name everywhere (from scope_1 to scope_12) everywhere else (db, rpc queries, etc)

3) a display_name to be the user-friendly UI label version (e.g. Region).

In practice they are used because of legacy differences between how different systems
refer to a location scope, and some hardcoded scopes in analytics side. Specifically,
there are several hardcoded scopes in the nlive side which need special
consideration. Those are:

11 scopes hardcoded in nlive:
- hardcoded_nlive_abstracts: scope_1, scope_2, scope_3, scope_4
- hardcoded_nlive_named: city, cluster, region, province, business_area, bussiness_sales_area, business_cluster

analytics_key should always use the abstract form (scope_x where x in 1..12)

If a new scope we want to add (e.g. "foo") is the hardcoded_nlive_named set of scopes scopemap_key should include the hardcoded nlive name (eg. region).

Else scopemap_key should include scope_x (x in 1..4)

In all cases the scope_name will be the same as the original scope (an actual name, not some scope_x form)


hierarchies
-----------

The hierarchies field holds a hierachical listing of a subset of the scope_names listed on scopes json.

This is used to provide an ordering for drill-down between scopes in Mapview.

The `cluster` attribute is used by the UI (consule mapview team for value per customer)

.. note::
    For fixed customers, the last entry in scopes list should be the "base location"
    they want to use (e.g. lto in singtel-fixed) [which might not be the actual bottom
    location, e.g. subscriber home].

    In fixed customers, data for the base location (what cellmap refers to as "location")
    is aggregated twice, once as the last listed scope, and another as cgi.

    This is done so that if the want to move the base location lower (more fine-grained)
    later on, we don't have it as cgi only.

