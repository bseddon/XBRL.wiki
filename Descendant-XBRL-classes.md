While use of the object-oriented features of PHP takes a back seat to arrays for reasons of performance, advantage of OO features is taken where it makes sense.  

An example is the implementation of specific taxonomy support.  The [XBRL](XBRL) class handles most of of the requirements of all taxonomies but there can be some taxonomy specific features or omissions than need to be plugged. For example, the namespaces used are likely to be different as is the file structure of the taxonomies.</p>

Even if the core XBRL class handles the needs of a specific taxonomy, having class for that taxonomy 
means it is named.  At the time of writing the following taxonomy classes which inherit from XBRL have been created

|Class            |Comment|
|-----------------|-------|
|XBRL_UK_GAAP     |UK GAAP taxonomy implementation|
|XBRL_UK_FRC      |xbrl.frc.org.uk (2014) implementation|
|XBRL_UK_AE       |UK Companies House Audit Exempt taxonomy|
|XBRL_US_GAAP_2015|Main US GAAP (SEC) taxonomy|

###Creating a descendant class

The purpose of implementing a descendant is to make sure the taxonomy is processed correctly and that the correct XBRL instance type is created on demand when a request to load a taxonomy schema is received.  This section reviews the customizations you can apply in a descendant class.  There are two classes of customization: those that are mandatory and those that are optional.

###Mandatory

<details>
<summary>**Include XBRL**</summary><p>
Make sure the XBRL class is imported.

```php
require_once('XBRL.php');
```
</p></details>

<details>
<summary>**Initialize**</summary><p>

The XBRL core implementation is called to load and compile taxonomies so it need to know which concrete instance to create to handle customizations.  

A descendant XBRL implementation will call:

|Function name                                 |Comment|
|----------------------------------------------|---|
|XBRL::add_namespace_to_class_map_entries      |To identify the namespaces of all the taxonomies used (the main taxonomy may include dependent taxonomies)|
|XBRL::add_entry_namespace_to_class_map_entries|To specify which of the taxonomies are used as entry points and could be used by and extension taxonomy|
|XBRL::add_xsd_to_compiled_map_entries         |This maps possible taxonomy schema file names to names used as compiled taxonomy files|

The calls will usually be implemented before the class is defined.  By way of an example, here is the implementation of these functions in the UK Audit Exempt (because they are simple!).

```php
$entrypoint_namespaces = array(
	"http://www.companieshouse.gov.uk/ef/xbrl/uk/fr/gaap/ae/2009-06-21",
);

XBRL::add_namespace_to_class_map_entries( array(
	"http://www.xbrl.org/uk/fr/gcd/2004-12-01",
	"http://www.xbrl.org/uk/fr/gaap/pt/2004-12-01",
	"http://www.companieshouse.gov.uk/ef/xbrl/uk/fr/gaap/ae/2009-06-21",
	"http://www.xbrl.org/uk/fr/gaap/ci/2004-12-01",
) + $entrypoint_namespaces, "XBRL_UK_AE" );
XBRL::add_entry_namespace_to_class_map_entries( $entrypoint_namespaces, "XBRL_UK_AE" );

XBRL::add_xsd_to_compiled_map_entries( array( "uk-gaap-ae-2009-06-21.xsd" ), "uk-ae" );
```
</p></details>

<details>
<summary>**Constructor**</summary><p>

This is an opportunity to set any specific number formatting options

```php
public function __construct()
{
	parent::__construct();

	// Display numbers with accuracy to 100K as millions to 1 decimal place.
	$this->setDisplayRoundingFactor( -5, 6, 'm' );
	$this->setDisplayRoundingFactor( -8, 9, 'b' );
}
```
</p></details>

### Optional

The XBRL class implements several functions descendant classes can implement to modify how taxonomies are processed.

<details>
<summary>**accumulateCommonHypercubesForNode**</summary><p>

Provides a descendant implementation a chance to define whether or not common hypercubes should be accumulated for a node.

* @param array $nodes An array of presentation hierarchy nodes
* @param string $roleRefKey
* @return bool True if primary items are allow (default: true)

```php
protected function accumulateCommonHypercubesForNode( $node, $roleRefKey )
{
	return parent::accumulateCommonHypercubesForNode( $node, $roleRefKey );
}
```
<p></details>

<details>
<summary>**afterMainTaxonomy**</summary><p>

Provides an opportunity for a descendant class implemenentation to take action when the main taxonomy is loaded

```php
protected function afterMainTaxonomy()
{
}
```
<p></details>

<details>
<summary>**beforeDimensionalPruned**</summary><p>

This function is overridden to prevent dimensions being removed from presentation linkode.  Generally dimensions are not useful in presentation linkbases.

* @param array $dimensionalNode A node which has element 'nodeclass' === 'dimensional'
* @param array $parentNode The parent node so it can be updated
* @return bool True if the dimensional information should be deleted

```php
protected function beforeDimensionalPruned( $dimensionalNode, &$parentNode )
{
	return parent::beforeDimensionalPruned( $dimensionalNode, $parentNode );
}
```
<p></details>

<details>
<summary>**displayNode**</summary><p>

Return false if the node should not be displayed.  May delegate to the taxonomy instance.

* @param array $node
* @return bool

```php
public function displayNode( $node )
{
	return return parent::displayNode( $node );
}
```
<p></details>

<details>
<summary>**excludeFromOutput**</summary><p>

Returns True if the $key is for a row that should be excluded from a report.

* @param string $key The key to lookup to determine whether the row should be excluded
* @param string $type The type of the item being tested (defaults to null)
* @return boolean

```php
public function excludeFromOutput( $key, $type = null )
{
	return parent::excludeFromOutput( $key, $type );
}
```
<p></details>

<details>
<summary>**formattedValue**</summary><p>

Returns the value of $element formatted according to the type defined in the taxonomy

* @param array $element A representation of an element from an instance document
* @param XBRL_Instance $instance An instance of an instance class related to the $element

```php
public function formattedValue( $element, $instance = null )
{
	return parent::formattedValue( $element, $instance );
}
```
<p></details>

<details>
<summary>**getDefaultCurrency**</summary><p>

Get the default currency

```php
public function getDefaultCurrency()
{
	return "USD";
}
```
<p></details>

<details>
<summary>**getProxyPresentationNodes**</summary><p>

Returns an array of locator(s) and corresponding presentation arc(s) that will be substituted for the $from in the $role

* @param string $roleUri A role Uri to identify the base presentation link base being modified.
* @return array An array of locators and links

```php
public function getProxyPresentationNodes( $roleUri )
{
	return parent::getProxyPresentationNodes( $roleUri );
}
```
<p></details>

<details>
<summary>**getTaxonomyDescriptionForId**</summary><p>

Returns a description for an element identified by href

* @param string $href  The id of the element for which a description is to be retrieved.  If only the fragment is provided, its assumed to be from the current taxonomy.
* @param null|array[string] (optional) $roles If true include the element text in the result.  If the argument is an array it will be an array of preferred labels.
* @param null|string $lang (optional) a language locale
* @return bool|string A description string or false

```php
public function getTaxonomyDescriptionForId( $href, $roles = null, $lang = null )
{
	return parent::getTaxonomyDescriptionForId( $href, $roles, $lang );
}
```
<p></details>

<details>
<summary>**getValidDimensionMembersForNode**</summary><p>

Provides this implementation an opportunity to provide a list of valid dimension members for a node. Doing this allows the use of elements in an instance document to be disambiguated. This function will be overridden in descendants.

* @param array $node The node of the element being processed
* @param array $ancestors An array containing the ids of the nodes leading to and including the current node
* @return array Returns an empty array

```php
public function getValidDimensionMembersForNode( $node, $ancestors )
{
	return parent::getValidDimensionMembersForNode( $node, $ancestors );
}
```
<p></details>

<details>
<summary>**importSchema**</summary><p>

This allows a descendant to add extra schemas.  For example, in the US GAAP implementation import schema is overrridden to import currency and country schemas which are referenced but not imported by us-types-2015-01-31.xsd

* @param string $schemaLocation The location of the schema file being loaded
* @param int $depth (optional) The nesting depth
* @param bool $mainSchema True if the schema being loaded is the main DTS schema (entry point)

```php
protected function importSchema( $schemaLocation, $depth = 0, $mainSchema = false )
{
	parent::importSchema( $schemaLocation, $depth, $mainSchema );
}
```
<p></details>

<details>
<summary>**primaryItemsAllowed**</summary><p>

Provides a descendant implementation a chance to define whether or not primary items are allowed for a node in a presentation hierarchy. In US-GAAP taxonomies, primary items are only relevant when there is a statement table.  Without this check, invalid hypercubes and dimensions can be added.

* @param array $nodes An array of presentation hierarchy nodes
* @param string $roleRefKey
* @return bool True if primary items are allow (default: true)

```php
protected function primaryItemsAllowed( $nodes, $roleRefKey )
{
	return parent::primaryItemsAllowed( $nodes, $roleRefKey );
}
```
<p></details>

<details>
<summary>**sanitizeText**</summary><p>

This function provides an opportunity for a taxonomy to sanitize and/or translate a string

* @param string $text The text to be sanitized
* @param string $type An optional element type such as num:integer
* @param string $language An optional language locale
* @return string The sanitized string

```php
public function sanitizeText( $text, $type = null, $language = null )
{
	return parent::sanitizeText( $text, $type = null, $language = null );
}
```
<p></details>

<details>
<summary>**treatAsText**</summary><p>

Returns true if the element value with the $key is defined as one to display as text

* @param string $key The key to lookup to determine whether the row should be treated as text
* @param string $type The type of the element
* @return boolean Defaults to false

```php
public function treatAsText( $key, $type )
{
	return parent::treatAsText( $key, $type );
}
```
<p></details>

<details>
<summary>**treatAsLabel**</summary><p>

Returns true if the element value with the $key is defined as one that should be used as a label - usually in tuple

* @param string $key The key to lookup to determine whether the row should be treated as a label
* @return boolean Defaults to false

```php
public function treatAsLabel( $key )
{
	return parent::treatAsText( $key );
}
```
<p></details>

<details>
<summary>**useAllRoles**</summary><p>

Whether all roles should be used when collecting primary items,

* @return bool True if all roles are to be used as the basis for collecting primary items

```php
protected function useAllRoles()
{
	return parent::useAllRoles();
}
```
<p></details>

<details>
<summary>**valueAlignmentForNamespace**</summary><p>

Gets the alignment for the element based on the type

* @param string $namespace
* @param string $name
* @return string The alignment to use

```php
public function valueAlignmentForNamespace( $namespace, $name )
{
	return parent::valueAlignmentForNamespace( $namespace, $name );
}
```
<p></details>


