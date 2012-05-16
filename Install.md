# Goals
* Install Ruby Enterprise Edition, a version of Ruby optimized for web applications.
* Install & configure Passenger, aka “mod_rails” – an Apache plugin that runs our application.
* Install Starling, a message-queue daemon that uses Memcached’s API, and Workling, a client daemon that handles messages as requests to requery sources for article data.
* Install the Ruby “gems” (library packages) that the Article-Level Metrics application requires.
* Install the Article-Level Metrics application itself using Capistrano.
Ruby Enterprise Edition can be downloaded from [http://www.rubyenterpriseedition.com/download.html](http://www.rubyenterpriseedition.com/download.html). Use the current version. It installs into a self-contained folder. We’ll also configure Apache to use it when running our application.

Rails applications run in a specific “environment”: “development” by default, or “test” or “production” as defined by a setting in the environment or Apache configuration. Each environment has its own set of configuration settings, database & log (so you can run different environments on the same machine out of the same source tree if you want).