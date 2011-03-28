Culling request is set in the parameters file. First of all, there is a default.freeeed.properties parameter file, which is always read by the program when it is run.

Secondly, you can overwrite its values by using the -param_file when running, and giving your additions there.

For example, if you run your program like this:

`java -jar dist/FreeEed -process local -param_file my.freeeed.properties`

then my.freeeed.properties should contain your parameters. 

The complete culling string syntax is found here: [[http://lucene.apache.org/java/3_0_3/queryparsersyntax.html]]. You must prefix your field with the work "content" to search in the document text, so for example

#cull=content:secret

means that you are looking for a word "secret" found in the text of the documents. Search in other metadata fields is coming soon.
