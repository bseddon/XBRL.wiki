In almost any scenario it is necessary to access and use values from an instance document.  This page reviews some of the features available to help access instance document values.  In the context of this project, they are referred to as 'entries'.

The start point is to load an instance document which will be something like this:

```php
/**
 * @var XBRL_Instance
 */
$instance = null;
$result = \XBRL_Instance::FromInstanceDocument( 'instance doc.xml', null, $instance );
```

The elements and values are available by calling the **getElements** function.  This function returns an 'InstanceElementsFilter' instance which provides functions to filter the elements in the instance document.

```php
/**
 * @var InstanceElementsFilter
 */
$elements = $instance->getElements();
```

Access to the raw elements is possible using the **getElements** function:

```php
$elements = $elements->getElements();
```

The elements array is indexed by the name of the element.  This name is the name given in the taxonomy element.  

Each element can have zero or more entries.  Each entry might be for a different context.  But if the loaded instance document source is, say, an iXBRL document where the same value is tagged in different sections of the source document then the entries might contain multiple copies of the same value.

In case this is a possibility the 'InstanceElementsFilter' class includes a function called **UniqueElementEntries**.
```php
$elements = $elements->UniqueElementEntries();
```

```php
$namedElements = $elements->ElementsByName( array( 'UKCompaniesHouseRegisteredNumber', 'BusinessReportName', 'ProfitLossForPeriod' ) );
