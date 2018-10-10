You probably want to put your Heroku app into maintenance mode if it's already live.

Make a data dump from your off-heroku deployment, and upload it to Amazon S3.

    > cknifepg capture
    Captured db20181005203956.dump.

    > cknifeaws fupload your-bucket-name db20181005203956.dump
    ...

Use cknifeaws to make a [presigned AWS S3 URL](https://docs.aws.amazon.com/AmazonS3/latest/dev/ShareObjectPreSignedURL.html) to your file. This creates 15 minute URLs by default (they expire after 15 minutes), but if you need to, you can change that with the `--duration` option, which takes an integer number of minutes. I use the default in this example.

    > bundle exec cknifeaws url your-bucket-name db20181005203956.dump
    ...(Amazon S3 url returned)...

Tell Heroku to restore from the url.

    > heroku pg:backups:restore 'https://s3.amazonaws.com/your-bucket-name/db20181005203956.dump?X-Amz-Expirblahblahblahblah' DATABASE_URL

Heroku will indicate when this task is done. Then it will hold your data.
