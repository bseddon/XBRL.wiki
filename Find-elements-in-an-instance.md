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

