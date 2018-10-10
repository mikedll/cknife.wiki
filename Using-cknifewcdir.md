This tool...

  1. finds files matching any patterns you give it
  2. counts the lines of code in those files
  3. sorts the files by line count in descending order
  4. prints each file name accompanied by its line count
  5. prints the total number of lines of code

It regards all lines as lines of code.

You can exclude directories from consideration with the `--skip` option.

    > bundle exec cknifewcdir *.rb *.js --skip=node_modules vendor
    LOC  File
    105  ./db/sample_data.rb
     96  ./config/environments/production.rb
     63  ./config/environments/development.rb
     57  ./db/schema.rb
     49  ./app/models/purchase_order.rb
     46  ./app/controllers/line_items_controller.rb
     46  ./config/environments/test.rb
     42  ./db/migrate/20180926111109_initial_schema.rb
     34  ./config/initializers/content_security_policy.rb
     34  ./config/puma.rb
     33  ./app/models/customer.rb
     30  ./app/models/item.rb
     26  ./app/javascript/support/urlHelper.js
     24  ./app/models/line_item.rb
     22  ./app/assets/javascripts/application.js
     22  ./app/javascript/support/appRoutes.js
     19  ./config/application.rb
     17  ./app/javascript/packs/application.js
     17  ./app/controllers/purchase_orders_controller.rb
     16  ./config/initializers/inflections.rb
     16  ./config/routes.rb
     14  ./config/initializers/assets.rb
     14  ./config/initializers/wrap_parameters.rb
     13  ./app/assets/javascripts/cable.js
     13  ./config/webpack/development.js
     13  ./config/webpack/loaders/vue.js
     12  ./app/controllers/items_controller.rb
     11  ./config/webpack/environment.js
     10  ./test/test_helper.rb
      8  ./config/initializers/application_controller_renderer.rb
      7  ./db/seeds.rb
      7  ./config/initializers/backtrace_silencers.rb
      6  ./config/webpack/loaders/coffee.js
      6  ./config/spring.rb
      5  ./config/initializers/cookies_serializer.rb
      5  ./config/environment.rb
      5  ./config/webpack/test.js
      5  ./config/webpack/production.js
      5  ./test/application_system_test_case.rb
      4  ./app/mailers/application_mailer.rb
      4  ./app/channels/application_cable/connection.rb
      4  ./app/channels/application_cable/channel.rb
      4  ./config/boot.rb
      4  ./config/initializers/filter_parameter_logging.rb
      4  ./config/initializers/mime_types.rb
      3  ./tmp/console.rb
      3  ./app/assets/config/manifest.js
      3  ./app/models/application_record.rb
      2  ./app/helpers/application_helper.rb
      2  ./app/jobs/application_job.rb
      2  ./app/controllers/application_controller.rb
    Total: 1012

You can specify where to start searching with the `--start` option, for example, `--start=path/to/a/project`.

This tool wraps the [`find`](http://man7.org/linux/man-pages/man1/find.1.html) and [`wc`](https://linux.die.net/man/1/wc) posix programs. `--verbose` is available to see the underlying command executed. Had it been used in the above example, you would have seen the following.

    > bundle exec cknifewcdir *.rb *.js --skip=node_modules vendor --verbose
    find . -type d \( -path ./node_modules -o -path ./vendor \) -prune -o \( -name *.rb -o -name *.js \)  -exec wc -l {} \;
    LOC  File
    105  ./db/sample_data.rb
     96  ./config/environments/production.rb
    ...
