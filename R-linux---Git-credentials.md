

## Dependencies before package installs:

* `sudo apt-get install libcurl4-openssl-dev libssl-dev`
* `sudo apt-get install libxml2-dev`

## Create PAT

* `usethis::create_github_token()`
* Use as normal, enter PTA instead of password
* `credentials::set_github_pat("YourPAT")`

## Useful links

* [Set-up gist](https://gist.github.com/Z3tt/3dab3535007acf108391649766409421)
* [Credential caching](https://happygitwithr.com/credential-caching.html#credential-caching)
