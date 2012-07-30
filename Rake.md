There are several ALM-specific rake tasks that help administer the ALM application.

### db_update.rake
    rake db:update [DOI=doi] [LIMIT=0] [LAZY=1] [SOURCE=name] [RAISE_ON_ERROR=0] [VERBOSE=0]

Update articles from sources. Options:
* `DOI=doi` Updates a single article. The given article must already exist in the database.
* `LIMIT=n` If specified and non-zero, will only update that many articles (the default, 0, means "all")
* `LAZY=0` If LAZY=0, stale and non-stale articles will be updated
* `SOURCE=name` If specified, articles will be updated using only this source
* `RAISE_ON_ERROR=1` Stops on first failure
* `VERBOSE=1` Noiser than usual

    rake db:update:all [LIMIT=0] [SOURCE=name] [RAISE_ON_ERROR=0] [VERBOSE=0]

Stale and non-stale articles will be updated. (Assumes `LAZY=0`.)

    rake db:update:one DOI=doi [LAZY=1] [SOURCE=name] [RAISE_ON_ERROR=0] [VERBOSE=0]

Updates a given article. The given article must already exist in the database.

    rake db:update:count

Returns a count of stale articles.

    rake db:update:reset

Mark all articles as stale. (Sets the `retrieved_a` column on articles and retrievals tables to be 01/01/1970)

    rake db:update:reset_all

Discard all retrievals from all sources and mark all articles as stale. (Deletes all rows from retrievals, citations and histories tables. Sets the `retrieved_at` column on articles table to be 01/01/1970)

    rake db:update:reenable

Reenable all disabled sources.

    rake db:update:dup_check [CLEANUP=1]

Scans the database for duplicate citations.

* `CLEANUP=1` The duplicate citation will be deleted and the citation count (on histories table) will be updated.

### doi_import.rake

    rake doi_import <DOI_DUMP

Bulk-load a file consisting of DOIs, one per line. it'll ignore (but count) invalid ones and those that already exist in the database.

Format for import file: 

    DOI Date(YYYY-MM-DD) Title

doi_import splits on white space for the first two elements, and then takes the rest of the line (title) as one element including any whitespace in the title.

### migrate_data.rake

### workers.rake

    rake workers:start_all

Start all the workers.

    rake workers:stop_all

Stop all the workers.

    rake workers:add_to_source [SOURCE=name]

Add one worker to a given source queue.

    rake workers:start_source [SOURCE=name]

Start all the workers for a given source queue.

    rake workers:stop_source [SOURCE=name]

Stop workers for a given source queue.

    rake workers:monitor

Monitor workers: check every two hours that workers are still running.

### queue.rake

### fake_update.rake

    rake db:update:fake [DOI=10.1371/bogus]

Generates a fake historical retrievals for a DOI (the DOI passed in should be a fake one) -- for development.
source_config.rake

    rake db:source_config

Dumps the configuration parameters for all configured sources.

### wsdl_scopus.rake

    rake wsdl:scopus

Re-generates the Ruby code that handles Scopus. These files are then checked into subversion like the rest of the code. This task will need to be run if if Scopus changes their API.