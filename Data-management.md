## Current state

There are only the official datasets, described by markdown files with yaml header: https://github.com/wisslab/judaicalink-site/tree/master/content/datasets

Rationale: This is great for long-term preservation, as only static files are needed to keep JudaicaLink up. 

Problems:
- We need "local" datasets in labs, i.e. a way to introduce and use datasets without necessarily publishing them on the main site.
- Maybe: support multiple sites, so that researchers could create and publish their own datasets?
- "Loaded" flag is probably better maintained somewhere else. Currently it is used by our deployment scripts to decide which data is loaded in the official endpoint. But then there is also the "loaded" and "indexed" flags in the labs database. 

  