#Installation

## Database

Before configuring Bookie, you should have an empty database set up for Bookie to use. You should also have the correct ActiveRecord database adapter installed. For example, if you are using MySQL, you should run the following command:

    gem install mysql2

## Configuration

The next step is to create the configuration file for Bookie. The format is described on the [Configuration format](Configuration-format) page. The default location of the file is `/etc/bookie/config.json`.

### Example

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

## Create tables

To create the tables for the database, execute the command `bookie-create-tables`.

## Set up cron jobs

Bookie is designed to 