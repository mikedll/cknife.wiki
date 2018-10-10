# Interact with Amazon Web Services (AWS)

Ensure you are familiar with the [AWS access key best practices](https://docs.aws.amazon.com/general/latest/gr/aws-access-keys-best-practices.html). You should not be using root-level access keys with this tool (or any tool).

This tool requires the following `cknife.yml` configuration, wherein you must put your AWS access key-secret pair:

    ---
    key: AKIAblahblahb...
    secret: 8xILhOsecretsecretsecretsecret...

If a `cknife.yml` configuration can't be found, this tool can also grab the key and secret from these environment variables, in this order:

  1. `KEY`, `SECRET`
  2. `AMAZON_ACCESS_KEY_ID`, `AMAZON_SECRET_ACCESS_KEY`

Here are the available commands. Further discussion about some of them follows.

    > bundle exec cknifeaws help 
    Commands:
      cknifeaws afew [BUCKET_NAME]                  # Show first 5 files in bucket
      cknifeaws create [BUCKET_NAME]                # Create a bucket
      cknifeaws create_cloudfront [BUCKET_NAME]     # Create a cloudfront distribution (a CDN)
      cknifeaws delete [BUCKET_NAME]                # Destroy a bucket
      cknifeaws download [BUCKET_NAME]              # Download all files in a bucket to CWD. Or one file.
      cknifeaws fdelete [BUCKET_NAME] [FILE_NAME]   # Delete a file in a bucket.
      cknifeaws fupload [BUCKET_NAME] [LOCAL_FILE]  # Upload a file to a bucket. Path to file is ignored.
      cknifeaws help [COMMAND]                      # Describe available commands or one specific command
      cknifeaws list                                # Show all buckets
      cknifeaws list_cloudfront                     # List cloudfront distributions (CDNs)
      cknifeaws list_servers                        # Show all servers
      cknifeaws show [BUCKET_NAME]                  # Show info about bucket
      cknifeaws start_server [SERVER_ID]            # Start a given EC2 server
      cknifeaws stop_server [SERVER_ID]             # Stop a given EC2 server (does not terminate it)
      cknifeaws upsync [BUCKET_NAME] [DIRECTORY]    # Push local files matching glob PATTERN into bucket. Ignore unchanged files.
      cknifeaws url [BUCKET_NAME] [FILE]            # Generate a temporary (15 minute) URL for a file.

## upsync

    Usage:
      cknifeaws upsync [BUCKET_NAME] [DIRECTORY]

    Options:
      [--public]             
      [--region=REGION]      
                             # Default: us-east-1
      [--noprompt=NOPROMPT]  
      [--glob=GLOB]          
                             # Default: **/*
      [--backups-retain]     
      [--days-retain=N]      
                             # Default: 30
      [--months-retain=N]    
                             # Default: 3
      [--weeks-retain=N]     
                             # Default: 5
      [--dry-run]            

Some examples:

Upload and sync `/tmp/*.sql` into `my-frog-app-backups`
bucket. Treat the files as backup files, and keep one backup
file for each of the last 5 months, 10 weeks, and 30 days.    

    > cknifeaws upsync my-frog-app-backups ./tmp --glob "*.sql" --noprompt --backups-retain true --months-retain 5 --weeks-retain 10 --days-retain 30

As above, but now do redis backup files (`./tmp/*.rdb`). these will
not produce namespace collisions with the sql files, and thus the same
bucket can be used to store backups for both .sql and .rdb files.

    > cknifeaws upsync my-frog-app-backups ./tmp --glob "*.rdb" --noprompt --backups-retain true --months-retain 5 --weeks-retain 10 --days-retain 30

**Warning:** Do not do the following instead of the above 2 commands, thinking it will
treat .sql and .rdb files separately. Instead, you will lose
some of your backup files.

    > cknifeaws upsync my-frog-app-backups ./tmp --glob "*" --noprompt --backups-retain true --months-retain 5 --weeks-retain 10 --days-retain 30

Dry run mode. Try one of the prior backups retain commands, but
let's see what will happen, first.

    > cknifeaws upsync my-frog-app-backups ./tmp --glob "*.sql" --noprompt --backups-retain true --months-retain 5 --weeks-retain 10 --days-retain 30 --dry-run

Uses multipart uploads with a chunksize of 10 megabytes to keep RAM
usage down.

It can be used to run a backups schedule with multiple classes of
files (partitioned by a glob pattern). _It is your responsibility to_
_generate one uniquely-named backup file per day_, as this tool does
not do that part for you (see [[Nightly Database Backups|Using cknife for Database Backups]]).

If you don't use the `backups-retain` option, then this tool is like a very
weak [rsync](https://rsync.samba.org) that can upload from a local filesystem into a bucket.
Which is also pretty useful.

The glob allows you to determine whether you want to recursively
upload an entire directory, or just a set of *.dat or *.sql files,
ignoring whatever else may be in the specified directory. This glob
pattern is appended to the directory you specify.

For determining whether to upload a file, it uses the file's local
filesystem modification time, and if there is a mismatch then it does
an md5 checksum comparison, and if there is a mismatch there, then the
local file will replace the remote one in S3. The file's local
filesystem modification time is stored on S3 in the S3 object's
metadata when the file is uploaded.

## download - Download an S3 bucket to a local directory

Sometimes you want to download an entire S3 bucket to your local
directory - a set of photos, for example.

    > cknifeaws help download 
    Usage:
      cknifeaws download [BUCKET_NAME]

    Options:
      [--region=REGION]  
                         # Default: us-east-1
      [--one=ONE]        

    Download all files in a bucket to CWD. Or one file.

Download entire my-photos bucket to CWD

    > cknifeaws download my-photos 

