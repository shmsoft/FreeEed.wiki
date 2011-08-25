# Purpose of the project

The purpose of the FreeEed - Free Electronic Evidence Discovery Project - is to lay down the foundation of a correctly architected system for eDiscovery, one that will be scalable to process and store any amounts of electronic information, and flexible enough to accommodate disparate sources of data collection, both now and in the future.

FreeEed embodies years of experience of its main designer, but it also incorporates perhaps hundreds of man-years of developers of other open-source projects that FreeEed relies on. This makes the code incredibly powerful and condensed. For example, processing of an email with all attachments takes one line. Reading remote network data source from file system, http, ftp, etc., takes three lines, which work for any protocol, and so on. Besides, FreeEed achieves top quality by using best practices, which results correct code that is easy to maintain.

Specifically, FreeEed software is intended to process any number of electronic documents, extract metadata and text, and cull them based on keywords. It produces a "load file", containing all available metadata, and an output zip file, which contains all of the text extracted from each document, as well as original (or "native") files.

_The two most important things about FreeEed:_

1 - It really works and can process data, make it searchable, and output results as a CSV file, with native documents in a zip file. No MS Office install is needed, although Ubuntu Linux is recommended.

2 - It is designed to be scalable. A future release will implement the ability to work on a Hadoop cluster of tens or hundreds of machines. Work will be divided among and processed by all the machines. It will also work on the Amazon EC2 cloud.


