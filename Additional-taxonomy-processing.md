<p>Once the link bases have been processed, there is further processing required for each role in the taxonomy.  Each role of the presentation link base (now a hierarchy of nodes) needs further processing:</p>

<details>
  <summary>1) Assign hypercubes to presentation link base nodes</summary><p>

<p>As this sounds, hypercubes are assigned to primary items in the presentation hierarchy.  Of course there may be nested primary items with different hypercubes and all this needs to be taken into account.</p>

<p>As the nodes are processed, they are assigned a ‘nodeclass’ which identified the node as ‘simple’, ‘dimensional’ or ‘primaryitem’.  This is useful when creating reports.</p>

</p></details>

<details>
  <summary>2) Prune assigned hypercubes</summary><p>

<p>Removes all nodes that are flagged with the 'nodeclass' 'dimensional' as these are not useful for reporting purposes.</p>

</p></details>

<details>
  <summary>3) Create hierarchy paths</summary><p>

The final step processing the presentation hierarchy is to generate a 'paths' index for each node (see above).  Performance is paramount but traversing a node hierarchy to find the right one to associate with instance element values is time consuming.  Instead an array is created, indexed by the node label, the contents of which are the paths to the node containing the label.  The same label may appear in nodes in different parts of the presentation hierarchy so the 'paths' array is an array of arrays.

```php
'my_presentation_label' = array(
	'\part1\part2\my_presentation_label',
	'\part3\part7\my_presentation_label'
)
```

</p></details>
