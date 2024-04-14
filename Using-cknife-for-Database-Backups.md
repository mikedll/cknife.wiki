
Here is how to use cknife to capture PostgreSQL backups and upload them to Amazon's S3 storage. Needing a backups scheme, such as this, is common. The approach here would be impractical if the subject database was very large, but many enterprise applications use a database that is not exceedingly large, so this would work.

cknife is invoked twice, once with `cknifepg`, and again with `cknifeaws`.

## Shell Script to Capture and Store the Database Backup in Amazon S3

    #!/bin/bash
    
    source "$HOME/.rvm/scripts/rvm";

    rvm use 2.0.0;

    cd path/to/backups/dir/with/cknife/config;

    cknifepg capture;

    cknifeaws upsync backups-bucket . --noprompt --backups-retain --glob="db*.dump";

    # Delete backups on local disk older than 7 days.
    find -mtime +7 -iname "*.dump" -delete
    
## Similar Shell Script for rbenv

```
#!/usr/bin/env bash

eval "$(/home/mrmike/.rbenv/bin/rbenv init - bash)"

cd "$HOME/apps/codetours/dbbackups"

rbenv shell 3.3.0

cknifepg capture;

cknifeaws upsync codetoursbackups . --noprompt --backups-retain --glob="db*.dump";

# Delete backups on local disk older than 7 days.
find -mtime +7 -iname "*.dump" -delete
```

You should create a `.ruby-version` locally to enable interactive use of the script.

## Crontab Entry to Call the Shell Script Daily at 2am.

Examine [crontab](http://en.wikipedia.org/wiki/Cron#Examples) for reference.

    # * * * * *  command to execute
    # │ │ │ │ │
    # │ │ │ │ │
    # │ │ │ │ └───── day of week (0 - 6) (0 to 6 are Sunday to Saturday, or use names; 7 is Sunday, the same as 0)
    # │ │ │ └────────── month (1 - 12)
    # │ │ └─────────────── day of month (1 - 31)
    # │ └──────────────────── hour (0 - 23)
    # └───────────────────────── min (0 - 59)

    0 2 * * *  path/to/the/shell/script > /dev/null
