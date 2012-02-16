**Below are project options and their explanations. It follows the actual *.project format used by FreeEed.**

files-per-zip-staging = 50

stage = 

output-dir = test-output/output

staging-dir = test-output/staging

project-name = My sample project

input = test-data/01-one-time-test,test-data/02-loose-files,test-data/03-enron-pst

custodian = c1,c2,c3

process-where = local

culling = 

metadata = standard

Possible choices for metadata: standard, all. "standard" option give the metadata found in the standard-metadata-names.properties file, with mapping; "all" option adds to this all found metadata, as reflected in the last line of the load file

field-separator = TAB

Possible choices for field-separator: TAB (\t), ONE ('\u0001')

file-system = local

skip = 1

Skip a certain number of documents, for testing purpose. For example, with skip = 1, every second document is skipped.