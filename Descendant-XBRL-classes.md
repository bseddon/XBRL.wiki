While use of the object-oriented features of PHP takes a back seat to arrays for reasons of performance, advantage of OO features is taken where it makes sense.  

An example is the implementation of specific taxonomy support.  The [XBRL](XBRL) class handles most of of the requirements of all taxonomies but there can be some taxonomy specific features or omissions than need to be plugged. For example, the namespaces used are likely to be different as is the file structure of the taxonomies.</p>

<p>Even if the core XBRL class handles the needs of a specific taxonomy, having class for that taxonomy 
means it is named.  At the time of writing the following taxonomy classes which inherit from XBRL have been created:</p>

<table>
	<colgroup>
		<col width="140px" />
		<col width="auto" />
	</colgroup>
	<thead>
		<tr>
			<th>Class</th>
			<th>Comment</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>XBRL_UK_GAAP</td>
			<td>UK GAAP taxonomy implementation</td>
		</tr>
		<tr>
			<td>XBRL_UK_FRC</td>
			<td>xbrl.frc.org.uk (2014) implementation</td>
		</tr>
		<tr>
			<td>XBRL_UK_AE</td>
			<td>UK Companies House Audit Exempt taxonomy</td>
		</tr>
		<tr>
			<td>XBRL_US_GAAP_2015</td>
			<td>Main US GAAP (SEC) taxonomy</td>
		</tr>
	</tbody>
</table>

### Creating a descendant class

The purpose of implementing a descendant is to make sure the taxonomy is processed correctly and that the correct XBRL instance type is created on demand when a request to load a taxonomy schema is received.  This section reviews the customizations you can apply in a descendant class.  There are two classes of customization: those that are mandatory and those that are optional.

##### Mandatory

Make sure the XBRL class is imported.

```php
require_once('XBRL.php');
```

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

**Constructor**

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

