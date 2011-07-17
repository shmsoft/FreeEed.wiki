# Culling

Culling request is set in the parameters file, described in the [[9 Processing parameters]] page.

The complete culling string syntax is found here: [[http://lucene.apache.org/java/3_0_3/queryparsersyntax.html]]. You must prefix your field with the work "content" to search in the document text, so for example:

`cull=content:secret`

means that you are looking for the word "secret" found in the text of the documents. (Search in other metadata fields is coming soon.)
