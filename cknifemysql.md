    > bundle exec cknifemysql help 
    Tasks:
      cknifemysql capture      # Capture a dump of the database to db(current timestamp).sql.
      cknifemysql help [TASK]  # Describe available tasks or one specific task
      cknifemysql restore      # Restore a file. Use the one with the most recent mtime by default. Searches for db*.sql files in the CWD.

This tool requires the following configuration in the `cknife.yml` file:

    mysql:
      host: localhost
      database: dbname
      username: dbuser
      password: dbpassword

Then you can capture a snapshot of your database.

    > bundle exec cknifemysql capture 
    mysqldump --defaults-file=my.cnf -h localhost -P 3306 -u dbuser dbname --add-drop-database --result-file=db20150617125335.sql
    Captured db20150617125335.sql.

Here is the sister restore command.

    > bundle exec cknifemysql restore 
    Restore db20150617125335.sql? y
    Doing restore...
    mysql --defaults-file=my.cnf -h localhost -P 3306 -u dbuser dbname
    source db20150617125335.sql;
    Restored db20150617125335.sql

**Important:** As you might have noticed, a `my.cnf` file is generated from your configuration, so that this tool can do its job. That file is removed when the command is done
executing.  This keeps your password off of the command line and
hidden from certain `top` or `ps` invocations by other users who may
be on the same machine. This rational is taken from the PostgreSQL
PGPASSFILE documentation. If this command error's-out, you'll be
warned to remove this file yourself for security purposes.
