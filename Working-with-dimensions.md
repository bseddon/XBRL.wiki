The 'XBRL' class provides a number of classes to access dimension information. Dimension information is defined in the definition linkbase.  All the definition information can be accessed the **getDefinitionRoleRefs** function:

```php
$roles = $xbrl->getDefinitionRoleRefs();
```

The function returns an array indexed by role.  So the list of taxonomy roles can be retrieved like this:

```php
$roles = array_keys( $roles );
```

But this is not the way to get dimension information.  The 'XBRL' class provides two groups of functions.

***
**This group of functions returns all items in the taxonomy.**

|Function                         |Comment |
|---------------------------------|--------|
|getDefinitionDimensionMembers    |These are elements in a definition linkbase that are not primary items|
|getDefinitionPrimaryItems        |Returns a list of all the primary items in the taxonomy|
|getDefinitionHypercubes          |Returns a list of the hypercubes in the taxonomy|
|getDefinitionDimensions          |Returns a list of the dimensions in the taxonomy|

***
**This group of function returns items for a specific role.**

|Function                         |Comment |
|---------------------------------|--------|
|getDefinitionRoleDimensionMembers|These are elements in a definition linkbase that are not primary items|
|getDefinitionRolePrimaryItems    |Returns a list of all the primary items for the role|
|getDefinitionRoleHypercubes      |Returns a list of the hypercubes in the role|
|getDefinitionRoleDimensions      |Returns a list of the dimensions in the role|

