# Silverstripe Search on Version Status
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-search-on-version-status.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-search-on-version-status)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-search-on-version-status/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-search-on-version-status/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-search-on-version-status/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-search-on-version-status?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/search-on-version-status/version)](https://packagist.org/packages/sunnysideup/search-on-version-status)
[![License](https://poser.pugx.org/sunnysideup/search-on-version-status/license)](https://packagist.org/packages/sunnysideup/search-on-version-status)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/search-on-version-status/d/monthly)](https://packagist.org/packages/sunnysideup/search-on-version-status)


## TL;DR

You can use it like this:

```php


use Sunnysideup\SearchOnVersionStatus\Forms\PublishedStateDropdown;
use Sunnysideup\SearchOnVersionStatus\Search\IsPublishedFilter;

class MyDataObject extends DataObject 
{
    private static $searchable_fields = [
        'ID' => [
            'field' => PublishedStateDropdown::class,
            'filter' => IsPublishedFilter::class,
            'title' => 'Status',
        ],
    ];

}
```

### Outstanding issues (Silverstripe 6 review)

- src/Search/IsPublishedFilter.php: excludeOne() uses MATCH ... AGAINST, which is not meaningful for version status (minor).
- src/Search/IsPublishedFilter.php: MODIFIED and PUBLISHED_CLEAN load every record into memory, which is slow on large tables (minor).


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/search-on-version-status
```

### Configuration



In the `_config` folder you will find the `search-on-version-status.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `search-on-version-status.yml.example` files into your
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
