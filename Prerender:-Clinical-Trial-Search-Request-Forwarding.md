# Standard Users

In order to minimize the number of dynamic requests to Drupal, Akamai forwarding rules are created to send all requests for clinical trial search pages to the same path on the origin server.

With the following exceptions, all paths under (and including) application's base URL are considered valid.

The exceptions are:

- /research/participate/clinical-trials-search/help
- /research/participate/clinical-trials-search/help/*
- /research/participate/clinical-trials-search/steps
- /research/participate/clinical-trials-search/steps/*
