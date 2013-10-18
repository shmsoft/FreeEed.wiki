# Let's start with Austin's letter and flesh this out

1) Pass 1   - Input Zip Files


* Map1 -> Explodes Zips into folders on HDFS (or other distributed system) by type
* Reduce1 -> kicks off new jobs by file type.
* Unknown/unsupported file type are reported

[MK] We can do this as a separate MR job. We can have multiple reducers here, we can use counters for stats (by file type). For finding out if a file type, we can (1) use extension and we would need a table of supported extension; (2) get the file type - but that means reading the file, and it will be slow; (3) Use Tika - the slowest. I would go with (1). I can implemented this right away, no road blocks. Special attention needs to be given to PST, and the only way to do a fast preview is by using a proprietary JPST driver.

2) Pass 2+  - Input from Previous Pass Reduce1 ([MK] to parallelize the PST processing)
* Map1    -> archives types (ZIP, PST, etc) are exploded into folders on HDFS by type ([MK] no explosion, keep reading from the mounted file system of TrueZip. But think of using first pass if it is in DB).
* Map2    -> Endstate documents (txt, doc, eml, etc) are processed
* Reduce1 -> Kicks off new jobs by file type. [MK]?
* Unknown/unsupported file type are reported
* Reduce2 -> Created PDFs, OCR, uploads to Solr as needed [MK] We need more of a workflow, not one chain of jobs that does it all.