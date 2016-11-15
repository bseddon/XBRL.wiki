The output of the taxonomy compilation process is a file that can be loaded quickly by the PHP engine complete with indexes for efficient processing in memory.

###JSON

Taxonomy data is stored in the file using the JSON format using the PHP function **json_encode**.  This function is called by the 'XBRL' function **toJSON**.

This project almost exclusively uses arrays to represent taxonomy information but usually these are indexed (or associative) arrays.  In other languages such as C# or Java these arrays would be knows as 'dictionaries' or 'hashtables'.  In JSON such arrays are represented as objects (data enclosed in curly braces).  In JSON arrays (data enclosed in square brackets) are arrays without an index.  

When a compiled taxonomy is loaded the internal function **fromJSON** is called which uses the PHP function **json_decode**.  The first parameter of **json_decode** is the name of a string variable containing the JSON content to load (or a filename).  The parameter second controls how PHP will load JSON objects (data enclosed in curly braces).  By default or if the second parameter is 'false' then PHP will create 'StdClass' instances for all objects.  If the second parameter is 'true' then objects are loaded as indexed (or associative) arrays. The function **fromJSON** sets the second parameter to 'true' so JSON objects are loaded as indexed arrays.

