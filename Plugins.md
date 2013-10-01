All Bookie plugins are modules that are dynamically included into Bookie's classes.

## Senders
A sender plugin provides a data source for a `Bookie::Sender` object.

All sender plugins are stored under <tt>bookie/senders</tt>.

Sender plugins contain the following methods:
- `each_job(filename) { |job| ... }`
    Yields each job in the given file *(in ascending order of end time)*
  
    The job object may be of any class, but it must have a `#to_model` method that returns a `Bookie::Database::Job` with all scalar fields filled in. (However, there is no need to set both `wall_time` and `end_time` because the model calculates `end_time` from `wall_time`.)

    For convenience, the object can include the `Bookie::ModelHelpers` module, which provides the `#to_model` method. To use this module, the object must have the following attributes:
    - `start_time`: the job's start time
    - either:
        - `wall_time`: the job's elapsed wall time, or
        - `end_time`: the job's end time
    - `cpu_time`: the job's used CPU time
    - `memory`: the job's used memory (See `memory_stat_type` below.)
    - `exit_code`: the job's exit code

    In addition, the job object must have the following attributes:
    - `user_name`: the name of the user who ran the job
    - `group_name`: the group name of the user who ran the job

- `memory_stat_type()`
    The type of memory statistic that is present in this system's job records
  
    Should be one of `:max`, `:avg`, or `:unknown`

- `system_type_name()`
    The name of the system type that jobs from this system will have
  
    For example, the `standalone` sender plugin has a `system_type_name`
  of "Standalone".

###<a id="included_senders"></a> Included sender plugins
- `standalone`: processes data from standalone Linux machines using acct(5)-formatted files (i.e. `pacct`)
- `torque_cluster`: processes data from TORQUE logs (`$TORQUEROOT/server_priv/accounting/YYYYMMDD`)

### Important notes
Bookie currently assumes that `each_job` yields the jobs in ascending order of end time. If this is not the case, some operations may "misbehave".

## Formatters
A formatter plugin takes information from a Bookie::Formatter object and formats it.

All formatter plugins are stored under `bookie/formatters`.

Formatter plugins contain the following methods:
- `open(filename)`
  Called at object creation; should be used to open files, etc.

- `do_print_summary(field_values)`
  Prints the contents of `field_values`, which is an array of values
  
  The labels for the values can be found in the array `Bookie::Formatter::SUMMARY_FIELD_LABELS`.
  
- `do_print_jobs(jobs)`
  Prints a list of all jobs in the query
  
  To obtain an array of data fields for each job, this method should call
  `Bookie::Formatter#fields_for_each_job(jobs)`, which will yield each job's fields to the
  given block. The labels for these fields are in `Bookie::Formatter::DETAILS_FIELD_LABELS`.

- `do_flush()`
  This method is optional. If the output needs to be flushed somehow after being written,
  the code to do so should be placed here.

### Included formatter plugins
- `stdout`: the default formatter; prints data on standard output
- `comma_dump`: outputs data in CSV format
- `spreadsheet`: outputs data in Microsoft Excel (*.xls) format
