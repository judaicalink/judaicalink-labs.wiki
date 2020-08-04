### Current state

There are only the official datasets, described by markdown files with yaml header: https://github.com/wisslab/judaicalink-site/tree/master/content/datasets

Rationale: This is great for long-term preservation, as only static files are needed to keep JudaicaLink up. 

Problems:
- We need "local" datasets in labs, i.e. a way to introduce and use datasets without necessarily publishing them on the main site.
- Maybe: support multiple sites, so that researchers could create and publish their own datasets?
- "Loaded" flag is probably better maintained somewhere else. Currently it is used by our deployment scripts to decide which data is loaded in the official endpoint. But then there is also the "loaded" and "indexed" flags in the labs database. 
- naming of datasets, slugs and files is inconsistent as we did not have any rules so far.
- classification of non-rdf data is insufficient. We at least have RDF, ElasticSearch, Beacon and probably some sort of full text format soon.
- Do we need a classification in original data and enrichment? Manual vs. automatic?

### Common structure

This is an example of the currently available metadata:
~~~
+++
author = "Maral Dadvar"
authorlink = "http://wiss.iuk.hdm-stuttgart.de/people/maral-dadvar"
date = "2018-10-04T10:37:07+02:00"
title = "Geographical Coordinates" 
dataslug = "geo-coordinates"
graph = "http://data.judaicalink.org/data/geo-coor"
loaded = true
category = "judaicalink"
example = "http://data.judaicalink.org/data/Aachen"
[[files]]
	url = "http://data.judaicalink.org/dumps/geo-coordinates/current/city-geocoor-05.ttl.gz"		
	description = "Geographical Coordinates of Cities"	
+++
~~~