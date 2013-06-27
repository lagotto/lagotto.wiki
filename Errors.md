This page lists the most common errors in the error log of the ALM application.

### Mendeley has exceeded maximum failed queries. Disabling the source.

A source will be temporarily disabled when there are too many errors. When this happens depends on two settings in the source configuration:

- maximum number of failed queries allowed before being disabled (default 200)
- maximum number of failed queries allowed in a time interval (default 86400 sec)