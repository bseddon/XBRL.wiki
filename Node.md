In several of the topics in this wiki reference is made to tree 'nodes'.  These are a collection of attributes stored in an array to represent a node in the tree structure implied by presentation and definition linkbases.  A single node can be a leaf or not. The only distinction is that a leaf node does not have any child nodes of its own.

In a strictly object-oriented implementation a node would be implemented in a class.  In this code a node is an array with each element of the array representing a property of the node.  Most values are those of the presentation arc.  The 'children' element is an array of other node arrays indexed by the href to the the element.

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
			<td>taxonomy_element</td>
			<td></td>
		</tr>
		<tr>
			<td>order</td>
			<td>The relative priority of this node within its parent</td>
		</tr>
		<tr>
			<td>priority</td>
			<td>The relative priority of this node within its parent if there is a conflict.  Primarily used with labels and formulas.</td>
		</tr>
		<tr>
			<td>use</td>
			<td>The type of use: optional|prohibited.  This is used to help authors of extension taxonomies to disable elements of ancestor taxonomy elements</td>
		</tr>
		<tr>
			<td>label</td>
			<td>The xlink label of the from</td>
		</tr>
		<tr>
			<td>arcrole</td>
			<td></td>
		</tr>
		<tr>
			<td>parent</td>
			<td>The href of the parent node (if there is one).  This is used by presentation linkbases</td>
		</tr>
		<tr>
			<td>parents</td>
			<td>An array of parents.  Each element is an array holding arc values for this node to each parent.</td>
		</tr>
		<tr>
			<td>children</td>
			<td>If it exists, this element contains an array child nodes.</td>
		</tr>
		<tr>
			<td>nodeclass</td>
			<td>The type of the node: simple|primaryitem|member|dimension|hypercube</td>
		</tr>
		<tr>
			<td>taxonomy_element</td>
			<td>Element details of the schema element of this node</td>
		</tr>
	</tbody>
</table>

See this [example of navigating a node tree](Navigating-a-node-tree).