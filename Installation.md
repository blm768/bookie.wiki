#Installation

## Database
Before configuring Bookie, you should have an empty database set up for Bookie to use. You should also have the correct ActiveRecord database adapter installed. For example, if you are using MySQL, you should run the following command:

    gem install mysql2

## Configuration
The next step is to create the configuration file for Bookie. The format is described on the [Configuration format](Configuration-format) page. The default location of the file is `/etc/bookie/config.json`; you should normally create it there.

### Example
```json
{
  "Database type" : "mysql2",
  "Database"      : "bookie",
  "Server"        : "localhost",
  "Port"          : 8080,
  "Username"      : "root",
  "Password"      : "test",
  "Hostname"      : "localhost",
  "System type"   : "torque_cluster",
  "Cores"         : 4,
  "Memory"        : 1000000000
}
```

## Create tables
To create the tables for the database, execute the command `bookie-create-tables`.

## Set up cron jobs
Bookie is designed to work with a scheduling system such as `cron`. There are two main steps to follow when setting up the `cron` jobs:

### Schedule `bookie-send`
A `cron` script should be set up to run the `bookie-send` command once per day, passing the name of the file containing the previous day's job records as the first argument. Other time intervals are possible, but they require more work and are beyond the scope of this document.

It is also possible to write a Ruby script instead of a shell script. For example, the following code could be used to send data from TORQUE cluster logs:
```ruby
#!/usr/bin/env ruby

require 'date'
require 'rubygems'
require 'bookie/sender'

config = Bookie::Config.new('/etc/bookie/config.json')
sender = Bookie::Sender.new(config)

date = Date.today - 1
filename = File.join(ENV['TORQUEROOT'], 'server_priv', 'accounting', date.strftime('%Y%m%d'))

sender.send_data(filename)
```

### Split the logs
Bookie is not designed to handle log files that contain records for both new and old jobs. For those files, such as the default Linux process accounting file, the old data must be split off to a new file after each run.

For example, the following script could be used to process Linux accounting data:
```ruby
#!/usr/bin/env ruby

require 'date'
require 'fileutils'
require 'rubygems'
require 'bookie/sender'

config = Bookie::Config.new('/etc/bookie/config.json')
sender = Bookie::Sender.new(config)

sender.send_data('/var/account/pacct')

date = Date.today - 1
#This code assumes that the /var/account_old directory already exists.
filename = "/var/account_old/pacct-#{date.strftime('%Y%m%d')}"
FileUtils.mv('/var/account/pacct', filename)
#Re-create pacct.
FileUtils.cp('/dev/null', '/var/account/pacct')
#Restore accounting. (Moving pacct turned it off.)
system('accton /var/account/pacct')
```

On systems such as TORQUE, where the logs are already split by day, this extra splitting step is unnecessary.
