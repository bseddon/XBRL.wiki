There are three major components provided by this project.  One provides the ability to read an existing taxonomy and access its content in a structured way.  Another provides the ability to load an instance document, relate that document to its respective taxonomy and access the values it contains.  These two components correspond to the two fundamental features of XBRL: the taxonomy and an instance document. The third component allows simple reports to be produced from an instance document and its related taxonomy.  Other pages in this wiki show how to use all these components.

These three components are implemented as classes, each in its own file: [XBRL](#xbrl-class), [XBRL_Instance](#xbrl-instance) and [XBRL_Report](#xbrl-report).

### Performance

On one hand it's great that taxonomies are defined using XML.  This allows taxonomy authors to define a great deal of semantic information in a way that that is structured and which can read by any application.  The disadvantage is that taxonomies are often huge XML documents that take appreciable amounts of time to parse.  The resulting document when in memory is normalized but not indexed.  This means it is relatively slow to load, parse and use taxonomy information which gets in the way of using XBRL in a \[non regulatory\] reporting scenario.

**Compiling**

The approach to address the performance problems of using taxonomy documents taken by this project is to 'compile' taxonomies.  This process reads the taxonomy information then stores it in indexed array (dictionaries) so key information can always be retrieved quickly. Where appropriate, such as with presentation and definition arc relationships, nested arrays are used to build a tree of nodes.  

Many times the generated arrays are highly de-normalized to reduce the number of look ups required.  For example, taxonomy element information is recorded with all nodes in trees generated from  presentation linkbase.  Nodes in the tree that represent primary items are identified and associated with the respective hypercube(s). 

Where appropriate additional indexes are added to make look up processes faster.  For example, it may be desirable to place instance document values in a node of a presentation tree.  Traversing the presentation linkbase tree to find nodes is not practical for real world cases because the search time to find a node is exponential.  By adding an index for the tree the required node can be identified and the path to the node in the tree retrieved and used.  Any one value may appear one or more times in the tree generated from presentation linkbase arc and these indexes accommodate this possibility.

The resulting set of in-memory arrays are then persisted to a file in a JSON format.  It turns out that PHP is very efficient reconstructing the in-memory, indexed arrays (dictionaries) from the persisted JSON. On a 1.7GHz single core laptop the compiled representation of the US GAAP 2015 taxonomy takes only a few hundred milliseconds to load.

### XBRL class

This class exposes all the features of a taxonomy.  For example, class properties allow a caller to access element definitions, and presentation and definition roles.  The class transforms the presentation linkbase arcs and locators into a hierarchy that can be navigated quickly. It also transforms the definition linkbase arcs and locators into hypercubes, dimensions and primary items (elements linked to one or more hypercubes).  Dimensions, their members and elements are made available as a hierarchy.

It also provides support for extension taxonomies which are routinely used by US corporations submitting returns to the SEC.

### XBRL Instance



### XBRL_Report
