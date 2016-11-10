The 'taxonomy_element' is an array representing the elements defined in the taxonomy schema file. Not all fields will exist in all elements. For example, 'balance' will only exist in numeric type elements. 'tuple_elements' when the substitution group is xbrli:tuple.

<table>
	<colgroup>
		<col width="140px" />
		<col width="auto" />
	</colgroup>
	<thead>
		<tr>
			<th>Key</th>
			<th>Comment</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>id</td>
			<td>A unique XML id. Usually the name (below) prefixed with a note of the taxonomy</td>
		</tr>
		<tr>
			<td>name</td>
			<td>A name for the element.  Does not have to be human cmprehensible.</td>
		</tr>
		<tr>
			<td>type</td>
			<td>A valid type.  It can be an XBRL defined type such as xbrli:stringItemType or a custom type.</td>
		</tr>
		<tr>
			<td>substitutionGroup</td>
			<td>The class of the element.  There are two main ones: xbrli:item and xbrli:tuple</td>
		</tr>
		<tr>
			<td>abstract</td>
			<td>If the value resolves to true (such as the value 1 or 'true' or 'yes') then the element is abstract and is not expected to be assigned a value.  
			Abstract elements are used in presentation hierarchies to add structure. Default value is false.</td>
		</tr>
		<tr>
			<td>nillable</td>
			<td>True if the value does not have to exist.  Default value is true.</td>
		</tr>
		<tr>
			<td>periodType</td>
			<td>This will be 'instant' for balance type items like cash or 'duration' for period type items like profit.</td>
		</tr>
		<tr>
			<td>balance</td>
			<td>Whether the element is naturally a debit or credit.</td>
		</tr>
		<tr>
			<td>tuple_elements</td>
			<td>This member will exist when the element is in the substitution group is xbrli:tuple.  See below for more information</td>
		</tr>
	</tbody>
</table>
