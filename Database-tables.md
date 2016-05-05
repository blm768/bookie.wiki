## users
Holds all users who have executed jobs

### Fields
- name (varchar): the user's name

## systems
Holds all systems that have reported jobs

If a system's specifications are changed, the current entry must be marked as decommissioned, and the user must create a new entry with the updated specifications. There may only be one active system entry (with a non-NULL end_time) at a time for each hostname.

### Fields
- name (varchar): the system's name (i.e. hostname)
- system_type_id (foreign key): the system's type

## system_capacities
Contains information about the capacity of each system. This includes a historical record of systems' past capacities, which is important for data analysis.

### Fields
- system_id (foreign key): the system which this capacity entry describes
- start_time (time): the time at which this capacity entry came into effect
- end_time (time): the time at which this capacity entry stopped being in effect (may be NULL)
- cores (integer): the number of cores on the system
- memory (integer): the memory (in KB) that the system contains

## system_types
Holds all system types

### Fields
- name (varchar): the name of the type
- memory_stat_type (integer): a code representing the type of memory statistic that the machine enters in the database (i.e. maximum, average, etc.)

## jobs
Holds all jobs that have been reported

### Fields
- user_id (foreign key): the user who executed the job
- system_id (foreign key): the system on which the job was executed
- start_time (time): the time that the job started
- end_time (time): the time that the job ended
- wall_time (integer): the number of seconds that the job executed
  - With the start_time and end_time fields, this is somewhat redundant, but it's useful for queries.
- cpu_time (integer): the number of seconds of CPU time used by the job
- memory (integer): the memory (in KB) used by the job
  - The exact meaning is dependent on the system type's memory_stat_type field
- exit_code (integer): the job's exit code

## job_summaries
Cached summaries of job data

### Fields
- user_id (foreign key): the user who executed the jobs
- system_id (foreign key): the system on which the jobs were executed
- date (date): the date for which the summary was made
  - Date boundaries are at 00:00:00 UTC, not at midnight in the local time zone.
- command_name (varchar): the name of the executed command
- cpu_time (integer): the total CPU time (in seconds) for the summarized jobs
- memory_time (integer): the total memory time (wall time * memory usage) in KB*s