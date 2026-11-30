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

## Outstanding issues (Silverstripe 6 review)

- src/Search/IsPublishedFilter.php: excludeOne() uses MATCH ... AGAINST, which is not meaningful for version status (minor).
- src/Search/IsPublishedFilter.php: MODIFIED and PUBLISHED_CLEAN load every record into memory, which is slow on large tables (minor).
