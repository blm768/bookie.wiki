# Command-line utilities

## Standard options
Unless otherwise specified, every tool accepts these options:
- `-c CONFIG_FILE`: specifies a configuration file to use
  - The default location of the configuration file is `/etc/bookie/config.json`.

## `bookie-data`
Retrieves summaries and other data from the database

### Usage
`bookie-data [options]`

In addition to the standard options, the following options are available:
- `-d, --details`: include a list of all jobs in the data set
- `-u, --user NAME`: filter by username
- `-g, --group NAME`: filter by group
- `-s, --system HOSTNAME`: filter by system
- `-t, --type TYPE`: filter by system type
- `-r, --time BEGIN,END`: filter by a time range
- `-o, --output-file FILENAME`: send formatted output to FILENAME (output format inferred from extension)
  
  The following formats are supported:
  - CSV (*.csv)
  - Microsoft Excel (*.xls)

### Notes
All statistics are calculated from the jobs that were entered into the database. If some of the jobs have not made it into the database (i.e. if the job is still running or belongs to a user whose jobs are excluded from tracking), those jobs will not appear in the statistics. Because of this, the statistics shown will probably be somewhat lower than the actual system load. If filters are applied to the data, the statistics will be calculated using only the jobs that pass through the filters, not all jobs that ran during the specified interval.

##<a id="send"></a> `bookie-send`
Sends data to the database and decommissions systems

### Usage
`bookie-send [filename] [options]`

If `filename` is specified, the contents of that file will be sent to the database.

In addition to the standard options, the following options are available:
- `--create [HOSTNAME [TIME]]`: Creates an entry in the database using the provided `hostname`

  The `hostname` defaults to this system's hostname.
  
  The given `time` is used as the starting time to calculate statistics such as available/used CPU time and should be at or before the start times of all of this system's jobs that will be recorded. The default is the current time.
- `--decommission [HOSTNAME [TIME]]`: Marks the system with the given `hostname`
  as decommissioned

  The `hostname` defaults to this system's hostname.
  
  The given `time` is used as the ending time for calculating statistics and should be the time at which the system was physically decommissioned. The default is the current time.

A `filename` and/or `--decommission` flag must be provided. Omitting both is
an error.

### Decommissioning systems
Whenever a system is taken off the network, it should be marked in the database as
decommissioned so it is not factored into the calculations for total available resources.
This should also be done when a system's specifications (number of CPUs, etc.) change so
that a new entry with the correct specifications can be generated.

### Memory requirements
Under testing, the memory usage appears to be about 4MB for every 50,000 jobs processed in a single run.

## `bookie-create-tables`
Creates and destroys the database tables that the other programs use

In addition to the standard options, the following options are available:
- `--drop`: drops all tables, prompting the use for confirmation first

If the `--drop` argument is not supplied, the tables are created instead.
