cknife includes the following executables.

  - [[cknifeaws|Using cknifeaws]]
  - [[cknifemail|Using cknifemail]]
  - [[cknifemon|Using cknifemon]]
  - [[cknifemysql|Using cknifemysql]]
  - [[cknifepg|Using cknifepg]]
  - [[cknifewcdir|Using cknifewcdir]]
  - [[cknifedub|Using cknifedub]]
  - cknifenowtimestamp

Some tools are too simple to require a separate Wiki page, so their usage is summarized here.

## Using cknifenowtimestamp

This tool just spits out the current time in a format that could be used in a backups file name.

    > cknifenowtimestamp 
    20181009214131

That's year 2018, month 10, day 09, 21:41:31 (military time). It's a call to `Time.now.strftime("%Y%m%d%H%M%S")`.

# Recipes

  - [[Nightly Database Backups|Using cknife for Database Backups]]
  - [[Load a Heroku PostgreSQL Database with Your Data|Load a Heroku PostgreSQL Database with Your Data]]
