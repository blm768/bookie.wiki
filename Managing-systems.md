Managing systems is one of the most important components of Bookie system administration. For now, system management involves some manual "database diving".

## Creation
The `--create` option of `bookie-send` is useful to create an entry in the database for a given system. See the [command line utilities](Command line utilities) page for more information. You may also add the system to the database manually.

You should also create an entry for the system in the `system_capacities` table. Set `start_time` to the time when the system became "available" for accounting purposes, i.e. the time when it was brought online or the time when you started tracking process accounting information for it.

## Decommissioning
When a system is decommissioned, set the `end_time` field of its last capacity entry accordingly.

## Upgrading
When you upgrade or replace a system, it's important to update its capacity in the database. Set the `end_time` of the system's current capacity entry to the time when you brought it down for maintenance. Then create a new entry and set its `start_time` to the time when the system came back online.