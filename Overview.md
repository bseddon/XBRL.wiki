There are three major components provided by this project.  One provides the ability to read an existing taxonomy and access its content in a structured way.  Another provides the ability to load an instance document, relate that document to its respective taxonomy and access the values it contains.  These two components correspond to the two fundamental features of XBRL: the taxonomy and an instance document. The third component allows simple reports to be produced from an instance document and its related taxonomy.  Other pages in this wiki show how to use all these components.

These three components are implemented as classes, each in its own file: XBRL, XBRL_Instance and XBRL_Report.

**XBRL class**

This class exposes all features of a taxonomy.  For example, class properties allow a caller to access element definitions, and presentation and definition roles.  The class transforms the presentation linkbase arcs and locators into a hierarchy that can be navigated quickly. It also transforms the definition linkbase arcs and locators into hypercubes, dimensions and primary items (elements linked to one or more hypercubes).  Dimensions, their members and elements are made available as a hierarchy.
