# Key

Col 1 - changed to use `get_relations_with_related_works`. One of `?`, `Y`, `N`.

Col 2 - passing or failing

    F - failing
    S - source changed
    T - source changed and tests pass
    V - verified actually working
    . - unknown

# Martin to do

    ?T datacite_github.rb
    ?T datacite_datacentre.rb
    ?F datacite_data.rb
    ?F datacite_import.rb
    ?T datacite_orcid.rb
    ?F datacite.rb
    ?T datacite_related.rb
    ?T github.rb

# Publisher not event agents

    ?T crossref_publisher.rb

# Low priority

    ?F wos.rb
    ?F scopus.rb
    ?F twitter_search.rb
    ?F wikipedia.rb
    ?F pub_med.rb
    ?F cross_ref.rb

# Publisher specific

    ?F twitter.rb
    ?. plos_comments.rb
    ?F plos_import.rb
    ?t article_coverage_curated.rb
    ?s article_coverage.rb
    ?. relative_metric.rb
    ?. dataone_counter.rb
    ?. dataone_import.rb
    ?. dataone_usage.rb
    ?. copernicus.rb
    ?. counter.rb


# Don't exist but data still there

    ?. connotea.rb
    ?x bloglines.rb
    ?x biod.rb
    ?. postgenomic.rb

# First priority

    YF crossref_orcid.rb
    YT ads_fulltext.rb 
    YT ads.rb
    YT bitbucket.rb
    ?F bmc_fulltext.rb
    ?F citeulike.rb
    ?F crossref_import.rb
    ?F europe_pmc_data.rb
    ?F europe_pmc_fulltext.rb
    ?F europe_pmc.rb
    ?. f1000.rb
    ?. facebook.rb
    ?. figshare.rb
    ?. mendeley.rb
    ?. nature_opensearch.rb
    ?F nature.rb
    ?F openedition.rb
    ?F orcid.rb
    ?. plos_fulltext.rb
    ?F pmc.rb
    ?F reddit.rb
    ?F researchblogging.rb
    ?F science_seeker.rb
    ?F wordpress.rb



# Failing specs

    ads_spec.rb
    article_coverage_curated_spec.rb
    bitbucket_spec.rb
    bmc_fulltext_spec.rb
    citeulike_spec.rb
    cross_ref_spec.rb
    crossref_import_spec.rb
    crossref_orcid_spec.rb
    csl_import_spec.rb
    datacite_data_spec.rb
    datacite_import_spec.rb
    datacite_spec.rb
    europe_pmc_fulltext_spec.rb
    europe_pmc_spec.rb
    nature_spec.rb
    openedition_spec.rb
    orcid_spec.rb
    plos_fulltext_spec.rb
    plos_import_spec.rb
    pmc_spec.rb
    pub_med_spec.rb
    reddit_spec.rb
    researchblogging_spec.rb
    science_seeker_spec.rb
    scopus_spec.rb
    twitter_search_spec.rb
    twitter_spec.rb
    wikipedia_spec.rb
    wordpress_spec.rb
    wos_spec.rb