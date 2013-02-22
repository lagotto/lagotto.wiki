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