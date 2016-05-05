Configuration information for Bookie is stored in Ruby files which use a custom configuration DSL. The files' format and purposes are described below.

## Database configuration (`/etc/bookie/database.rb`)
```ruby
db_type 'mysql'    # the type of database to be used (corresponds to an Active Record connection adapter type)
server 'localhost' # the database server
port 8080          # the database port (optional)
database 'bookie'  # the database name
username 'blm768'  # the database user
password 'test'    # the database password
```
## Sender configuration (`/etc/bookie/sender.rb`)
This file contains configuration information used by `bookie-send`.

```ruby
hostname 'localhost'      # the hostname of the machine with which the sent jobs should be associated
system_type 'standalone'  # the system's type
filter_jobs do |job|      # a filter to specify which jobs are actually sent to the database
  job.user_name != 'root' # example: send only jobs run by non-root users.
end
```
