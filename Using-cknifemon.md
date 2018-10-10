This tool can create a daemon (background process) that sends out a PUT request every fifteen minutes to a server you configure.

This requires a `cknife.yml` configuration is as follows:

    mon:
      url: http://some.server.com/monitored_computers/heartbeat
      api_key: someapikey

Here are the commands.

    > bundle exec cknifemon help 
    Commands:
      cknifemon help [COMMAND]  # Describe available commands or one specific command
      cknifemon restart         # Restart monitor.
      cknifemon start           # Start monitor.
      cknifemon status          # Show status of monitor.
      cknifemon stop            # Stop monitor.

This tool was designed to work with my [CRM app](https://github.com/mikedll/mriveracrm), but you can configure the url to be any endpoint for your own monitoring purposes. What you do with the PUT requests is up to you.
For example, you can
configure alerts on a server application you control, should the requests stop arriving (indicating a possible problem).
