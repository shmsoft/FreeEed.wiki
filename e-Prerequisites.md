# Prerequisites

Ubuntu Linux

Latest Java from Oracle

Note: Natty Narwhal has a problem with Java Oracle install, and the workaround is to do this:

sudo add-apt-repository ppa:ferramroberto/java

sudo apt-get update

sudo apt-get install sun-java6-jre sun-java6-plugin sun-java6-fonts 

FreeEed uses some Linux utilities that should be pre-installed. Here are the installation instructions:

[readpst](http://www.five-ten-sg.com/libpst/packages/) - used for extracting emails and contacts from Microsoft Outlook (PST) files. The easiest way to get and install it is by running the following command:

**sudo apt-get install readpst**
(It is only needed for processing PST's, and if you don't have it - FreeEed will tell you).