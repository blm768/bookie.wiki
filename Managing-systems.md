The `bookie-send` tool is used to manage systems in the database. There are two main operations that may be performed on a system, creation and decommissioning.

## Creation
The `--create` option is used to create an entry in the database for a given system. See the [command line utilities](Command line utilities) page for more information.

## Decommissioning
The `--decommission` option is used to mark a system as decommissioned. Before decommissioning, you should make sure that all jobs have been recorded in the database.

## Upgrading
When you upgrade or replace a system, Bookie treats it as a completely new system in the database. You should mark the old system as decommissioned, perform your maintenance, update the configuration file, and create a new entry for the upgraded/replaced system. If you forget to mark the system as decommissioned but still update the configuration file to match the new specifications, Bookie will refuse to record jobs on that system because the database will not have correct information for calculating statistics. You will have to mark the system as decommissioned and create a new entry before you can record new jobs.