This is a command line SMTP client. You might use this to send an email from a script. This has been successfully tested with the SMTP interface to [Amazon SES](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/Welcome.html) and
[Sendgrid](https://sendgrid.com). It should work with [Postmark](https://postmarkapp.com) too.

This tool requires the following `cknife.yml` configuration section. I think the `domain` field is optional, and I'm not sure what is usually put in the `authentication` field, but this tool will make use of it if you enter it.

    mail:
      from: "Rick Santana <rick.santana@example.com>"
      authentication: login
      address: smtp-server
      port: smtp-port (defaults to 587)
      username: yoursmtpusername
      password: yoursmtppassword
      domain: domain-if-you-like.com

# Send an email

Email sending is the only available command for now.

    > bundle exec cknifemail help mail
    Usage:
      cknifemail mail [RECIPIENT] [SUBJECT] [TEXT_FILE]

    Options:
      [--from=FROM]                            
      [--simple-format], [--no-simple-format]  
                                               # Default: true

[TEXT_FILE] is a file on the disk that you create before invoking this command. You write your email message in plaintext in it.

The `simple_format` option is available to help format plaintext
emails whose bodies you don't want messed up when newlines are ignored
with html formatting. This is helpful for when log files are included
in email bodies.
