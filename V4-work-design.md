# Let's start with Austin's letter and flesh this out

1) Pass 1   - Input Zip Files
              - Map1    -> Explodes Zips into folders on HDFS (or other
distributed system) by type
            - Reduce1 -> kicks off new jobs by file type.
Unknown/unsupported file type are reported
2) Pass 2+  - Input from Previous Pass Reduce1
            - Map1    -> archives types (ZIP, PST, etc) are exploded
into folders on HDFS by type
            - Map2    -> Endstate documents (txt, doc, eml, etc) are
processed
            - Reduce1 -> Kicks off new jobs by file type.
Unknown/unsupported file type are reported
            - Reduce2 -> Created PDFs, OCR, uploads to Solr as needed.