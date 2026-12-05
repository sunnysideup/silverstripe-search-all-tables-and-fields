# Silverstripe search_all_tables_and_fields module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-search_all_tables_and_fields.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-search_all_tables_and_fields)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-search_all_tables_and_fields/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-search_all_tables_and_fields/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-search_all_tables_and_fields/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-search_all_tables_and_fields?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/search_all_tables_and_fields/version)](https://packagist.org/packages/sunnysideup/search_all_tables_and_fields)
[![License](https://poser.pugx.org/sunnysideup/search_all_tables_and_fields/license)](https://packagist.org/packages/sunnysideup/search_all_tables_and_fields)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/search_all_tables_and_fields/d/monthly)](https://packagist.org/packages/sunnysideup/search_all_tables_and_fields)


## TL;DR

### how to use:

To use this module, install it and run the following from the command line: 
```shell
    # search
    vendor/bin/sake dev/tasks/search-all-tables-and-fields s=foo 

    # replace
    vendor/bin/sake dev/tasks/search-all-tables-and-fields s=foo r=bar c=0 f=0
```
- s = search term
  
- r = replace terms (optional)
  
- c = is case sensitive? (optional)
  
- f = is full cell value match (as opposed to partial match) (optional)


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/search_all_tables_and_fields
```

### Configuration



In the `_config` folder you will find the `search_all_tables_and_fields.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `search_all_tables_and_fields.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
