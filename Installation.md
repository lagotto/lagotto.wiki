ALM is a typical Ruby on Rails web application with the following requirements:

* Ruby 1.9.3
* CouchDB 1.1

CouchDB is used to store the responses from external API calls, MySQL is used for everything else. The application has been tested with Apache/Passenger, but should also run in other deployment environments, e.g. Nginx/Unicorn or WEBrick. ALM uses Ruby on Rails 3.2.x. The application has extensive test coverage using Rspec and Cucumber.

#### Ruby 1.9
ALM requires Ruby 1.9.3. Not all Linux distributions include Ruby 1.9 as a standard install, which makes it more difficult than it should be. [RVM][rvm] and [Rbenv][rbenv] are Ruby version management tools for installing Ruby 1.9. Unfortunately they also introduce additional dependencies.

#### Installation Options
There are many installation options, but the following two should cover most scenarios:

* on a development machine: installation in a virtual machine via Vagrant is strongly recommended
* on a server: manual installation is recommended, with code updates via Capistrano

Instructions for automated installation via VMware or Amazon EC2 will be added soon. Hosting the ALM application at a Platform as a Service (PaaS) provider such as Heroku is possible, but has not been tested.

## Automatic Installation using Vagrant
This is the preferred way to install the ALM application on a development machine. The application will automatically be installed in a self-contained virtual machine. Download and install [Virtualbox][virtualbox] and [Vagrant][vagrant]. Then install the application with:
    
    git clone git://github.com/articlemetrics/alm.git
    cd alm
    vagrant up
      
[virtualbox]: https://www.virtualbox.org/wiki/Downloads
[vagrant]: http://downloads.vagrantup.com/
[rvm]: https://rvm.io
[rbenv]: https://github.com/sstephenson/rbenv

This installs the ALM server on a Ubuntu 12.04 virtual machine. After installation is finished (this can take up to 15 min on the first run) you can access the ALM application with your web browser at

    http://localhost:8080

or

    http://33.33.33.44

The username and password for the web interface are `articlemetrics`. The code for the ALM application is in a shared folder and can be reached both from the host and virtual machine. To get to the application root directory in the virtual machine, do

    vagrant ssh
    cd /vagrant
	
The `vagrant` user on the virtual machine has the password `vagrant`, and has sudo privileges. The Rails application runs in Development mode. The MySQL password is stored at `config/database.yml`, CouchDB is set up to run in **Admin Party** mode, i.e. without usernames or passwords. The database servers can be reached from the virtual machine or via port forwarding. 

## Manual installation for development
These instructions assume a default installation of Ubuntu 12.04. Installation on other Unix/Linux platforms should be similar, but may require additional steps to install Ruby 1.9.

Manual installation is typically done on production servers. The directory layout will therefore be different from a development machine and typically includes a `shared` folder for configuration and log files. 

#### Update package lists

    sudo apt-get update

#### Install required packages

    sudo apt-get install curl git-core patch \
    build-essential bison zlib1g-dev libssl-dev \
    libxml2-dev autotools-dev libcurl4-openssl-dev \
    libxslt1-dev libyaml-0-2 autoconf automake libreadline6-dev \
    libyaml-dev libtool

#### Install databases

    sudo apt-get install couchdb mysql-server

#### Install Ruby 1.9.3

    sudo apt-get install ruby1.9.3

#### Install Javascript

    sudo apt-get install nodejs nodejs-dev

#### Install Bundler
Bundler is a tool to manage dependencies of Ruby applications: http://gembundler.com

    sudo gem install bundler

#### Install ALM databases

    cd /var/www/alm
    rake db:setup RAILS_ENV=development
    curl -X PUT http://localhost:5984/alm/

#### Install Apache and dependencies required for Passenger

    sudo apt-get install apache2 apache2-prefork-dev libapr1-dev libaprutil1-dev

#### Install and configure Passenger
Passenger is a Rails application server: http://www.modrails.com

    sudo gem install passenger -v 3.0.19
    sudo passenger-install-apache2-module --auto

#### Enable Passenger module

    # /etc/apache2/mods-available/passenger.load
    LoadModule passenger_module /var/lib/gems/1.9.1/gems/passenger-3.0.19/ext/apache2/mod_passenger.so

    # /etc/apache2/mods-available/passenger.conf
    PassengerRoot /var/lib/gems/1.9.1/gems/passenger-3.0.19
    PassengerRuby /usr/bin/ruby1.9.1

    sudo a2enmod passenger

#### Set up virtual host
Please use appropriate settings for `ServerName`. Also don't forget to add`AllowEncodedSlashes On` to the Apache virtual host file in order to keep Apache from messing up encoded embedded slashes in DOIs:

    # /etc/apache2/sites-available/alm
        <VirtualHost *:80>
      ServerName EXAMPLE.ORG
      DocumentRoot /var/www/alm/public

      <Directory /var/www/alm/public>
        Options FollowSymLinks
        AllowOverride None
        Order allow,deny
        Allow from all
      </Directory>

      # Important for ALM: keeps Apache from messing up encoded embedded slashes in DOIs
      AllowEncodedSlashes On

    </VirtualHost>

#### Set ALM configuration settings
You want to at least set the MySQL username/password in database.yml, using the credentials that you generated earlier.

    cd /var/www/alm
    cp config/database.yml.example config/database.yml
    cp config/settings.yml.example config/settings.yml

#### Start Apache

    sudo a2dissite default
    sudo a2ensite alm
    sudo service apache2 reload

## Remote Installation via Capistrano
This is the recommended strategy for production servers and uses Capistrano, a deployment automation tool: http://capistranorb.com. Capistrano takes care of code updates, database migrations and server restarts, but you still have to do the initial server setup. Please follow the steps for manual installation, but there are three important differences:

    # We will do this step with Capistrano, and we need RAILS_ENV=production
    rake db:setup RAILS_ENV=development

    # /etc/apache2/sites-available/alm
    DocumentRoot /var/www/alm/current/public
    <Directory /var/www/alm/current/public>

    # Add these two files from your development machine, change settings as needed
    /var/www/alm/database.yml
    /var/www/alm/settings.yml
    
    sudo chown deploy:deploy /var/www/alm/shared/database.yml
    sudo chown deploy:deploy /var/www/alm/shared/settings.yml

Capistrano requires a local installation of the ALM app, done either via Vagrant or manually (see above). The following commands are issued on the local installation.

#### Install Capistrano

    sudo gem install capistrano
    
#### Go to project root, then enable Capistrano

    cd /var/www/alm
    capify .

#### Edit deployment configuration
Edit the deployment configuration file that was just created by Capistrano

    # /var/www/alm/config/deploy.rb
    require "bundler/capistrano"
    load 'deploy/assets'

    server "EXAMPLE.ORG", :app, :web, :db, :primary => true

    set :application, "alm"
    set :user, "deploy"
    set :group, "deploy"
    set :password, "EXAMPLE"
    set :deploy_to, "/var/www/#{application}"
    set :deploy_via, :remote_cache
    set :use_sudo, false

    set :scm, "git"
    set :repository, "git://github.com/articlemetrics/alm.git"
    set :branch, "master"

    set :bundle_without, [:development, :test]
   
    set :ruby_vm_type,      :mri        # :ree, :mri
    set :web_server_type,   :apache     # :apache, :nginx
    set :app_server_type,   :passenger  # :passenger, :mongrel
    set :db_server_type,    :mysql      # :mysql, :postgresql, :sqlite

    set :keep_releases, 5

    namespace :deploy do
      task :start do ; end
      task :stop do ; end
      task :restart, :roles => :app, :except => { :no_release => true } do
        run "#{try_sudo} touch #{File.join(current_path,'tmp','restart.txt')}"
      end
    end

    before "deploy:assets:precompile" do
      run ["ln -nfs #{shared_path}/settings.yml #{release_path}/config/settings.yml",
       "ln -nfs #{shared_path}/database.yml #{release_path}/config/database.yml",
       ].join(" && ")
    end

#### Setup remote server

    cd /var/www/alm
    cap deploy:setup

#### Deploy your application

    # only need on first deploy, database migrations and setup of sources
    cap deploy:migrations
    cap deploy:seed

## Setup

Nine sources are preconfigured, 5 of them are not activated because you have to first supply passwords or API keys for them. CiteULike, PubMed Central Citations, Wikipedia and ScienceSeeker can be used without further configuration. Twenty-five sample articles from PLOS and Copernicus are provided.

Groups and sources are already configured if you installed via Chef/Vagrant, or if you issued the `rake db:setup` command. You can also add groups and sources later with `rake db:seed`. 

The admin user can be created when using the web interface for the first time. After logging in as admin you can add articles and configure sources.

The following configuration options for sources are stored in `source_configs.yml`:

* job_batch_size: number of articles per job (default 200)
* staleness: refresh interval (default 7 days)
* batch_time_interval (default 1 hour) 
* requests_per_day (default nil) 

The following configuration options for sources are available via the web interface:

* timeout (default 30 sec)
* disable delay (default 10 sec)
* number of workers for the job queue (default 1)
* whether the results can be shared via the API (default true)
* maximum number of failed queries allowed before being disabled (default 200)
* maximum number of failed queries allowed in a time interval (default 86400 sec)

Through these setup options the behavior of sources can be fine-tuned. Please contact us if you have any questions.

### Adding articles

Articles can be added via the web interface (after logging in as admin), or via `rake doi_import <DOI_DUMP` (see below).

### Adding metrics

Metrics are automatically added in the background, using the [delayed_job](https://github.com/collectiveidea/delayed_job) queuing system. The results returned by external APIs are stored in CouchDB.

When we have to update the metrics for an article (determined by the staleness interval), a job is added to the background queue for that source. A delayed_job worker will then process this job in the background. We have to set up a queue and at least one worker for every source. In development mode this is done with `foreman`, using the configuration in `Procfile`:
    
    foreman start
    
In production mode the background processes run via the `upstart`system utility. The Chef/Vagrant setup has the upstart scripts already configured, otherwise this can be done (where USER is the user running the web server) via

    rvmsudo foreman export upstart /etc/init -a alm -f Procfile.prod -l /USER/log -u USER

Replace ``rvmsudo`` with ``sudo`` if you don't use RVM.

    sudo gem install capistrano
    
**Go to project root, then enable Capistrano**

    cd alm
    capify .

**Edit deployment configuration**

    # config/deploy.rb
    require "bundler/capistrano"
    load 'deploy/assets'

    server "EXAMPLE.ORG", :app, :web, :db, :primary => true

    set :application, "alm"
    set :user, "www-data"
    set :group, "www-data"
    set :password, "EXAMPLE"
    set :deploy_to, "/var/www/#{application}"
    set :deploy_via, :remote_cache
    set :use_sudo, false

    set :scm, "git"
    set :repository, "git://github.com/articlemetrics/alm.git"
    set :branch, "master"

    set :bundle_without, [:development, :test]
   
    set :ruby_vm_type,      :mri        # :ree, :mri
    set :web_server_type,   :apache     # :apache, :nginx
    set :app_server_type,   :passenger  # :passenger, :mongrel
    set :db_server_type,    :mysql      # :mysql, :postgresql, :sqlite
    set :rvm_ruby_string, :local

    set :keep_releases, 5

    namespace :deploy do
      task :start do ; end
      task :stop do ; end
      task :restart, :roles => :app, :except => { :no_release => true } do
        run "#{try_sudo} touch #{File.join(current_path,'tmp','restart.txt')}"
      end
    end

    before "deploy:assets:precompile" do
      run ["ln -nfs #{shared_path}/config/settings.yml #{release_path}/config/settings.yml",
       "ln -nfs #{shared_path}/config/database.yml #{release_path}/config/database.yml",
       ].join(" && ")
    end

**Setup server**

    cap deploy:setup

**Configure Server**

    sudo mkdir /var/www/alm/shared/config
    sudo chown deploy:deploy /var/www/alm/shared/config

    # Add these two files from your development machine, add configuration
    /var/www/alm/shared/config/database.yml
    /var/www/alm/shared/config/settings.yml
    
    sudo chown deploy:deploy /var/www/alm/shared/config/database.yml
    sudo chown deploy:deploy /var/www/alm/shared/config/settings.yml

**Deploy your application**

    # only need on first deploy, database migrations and setup of sources
    cap deploy:migrations
    cap deploy:seed

In a manual installation the following configuration files have to be created using the examples provided:

* config/database.yml
* config/settings.yml

Don't forget to set up the CouchDB URL in `settings.yml` and include username and password if necessary:

    couchdb_url: http://localhost:5984/alm/
or

    couchdb_url: http://username:password@localhost:5984/alm/

Also don't forget to add this to the Apache virtual host file in order to keep Apache from messing up encoded embedded slashes in DOIs:

    AllowEncodedSlashes On

## Setup

Nine sources are preconfigured, 5 of them are not activated because you have to first supply passwords or API keys for them. CiteULike, PubMed Central Citations, Wikipedia and ScienceSeeker can be used without further configuration. Twenty-five sample articles from PLOS and Copernicus are provided.

Groups and sources are already configured if you installed via Chef/Vagrant, or if you issued the `rake db:setup` command. You can also add groups and sources later with `rake db:seed`. 

The admin user has been created by Vagrant (username/password `articlemetrics`), otherwise will be created when using the web interface for the first time. After logging you can add articles and configure sources.

The following configuration options for sources are stored in `settings.yml`:

* job_batch_size: number of articles per job (default 200)
* staleness: refresh interval (default 1 day, 1 day, 7 days, 1 month; depending on article age)
* batch_time_interval (default 1 hour) 
* requests_per_day (default nil) 

The following configuration options for sources are available via the web interface:

* timeout (default 30 sec)
* disable delay (default 10 sec)
* number of workers for the job queue (default 1)
* maximum number of failed queries allowed before being disabled (default 200)
* maximum number of failed queries allowed in a time interval (default 86400 sec)

Through these setup options the behavior of sources can be fine-tuned. 

### Adding articles

Articles can be added via the web interface (after logging in as admin), or via `rake doi_import <DOI_DUMP`.

### Adding metrics

Metrics are automatically added in the background, using the [delayed_job](https://github.com/collectiveidea/delayed_job) queuing system. The results returned by external APIs are stored in CouchDB.

When we have to update the metrics for an article (determined by the staleness interval), a job is added to the background queue for that source. A delayed_job worker will then process this job in the background. We have to set up a queue and at least one worker for every source. In development mode this is done with `foreman`, using the configuration in `Procfile`:
    
    foreman start
    
In production mode the background processes can be run via the `upstart` system utility. The Chef/Vagrant setup has the upstart scripts already configured, otherwise this can be done via

    sudo foreman export upstart /etc/init -a alm -f Procfile.prod -l /USER/log -u USER

For small servers we don't want to run two background processes for every source, but instead do

    sudo foreman export upstart /etc/init -a alm -f Procfile.staging -l /USER/log -u USER

The background processes can then be started or stopped using Upstart:

    sudo start alm
    sudo stop alm