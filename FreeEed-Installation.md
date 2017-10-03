## Multiple installations are pre-built and can be found on [FreeEed.org](http://www.freeeed.org)

# Installation

Install Ubuntu  
Install the latest Java from Oracle/Sun (if you don't have it) 

    sudo apt-get update && sudo apt-get -y upgrade 
    sudo apt-get install software-properties-common 
    sudo apt-add-repository ppa:webupd8team/java 
    sudo apt-get update 
    sudo apt install oracle-java8-installer 

Unpack the zip into the install your home folder  
Verify the install by double-clicking on `run_gui.sh`   

To install readpst, download the latest package from here: http://www.five-ten-sg.com/libpst/packages/. 
Unzip

    http://www.five-ten-sg.com/libpst/packages/libpst-0.6.71.tar.gz  
    tar xf libpst-0.6.71.tar.gz 

and follow the instructions in README. 
Before the build, on Ubuntu you will need

    sudo apt-get install python-dev
    sudo apt-get install libboost-python-dev
    sudo apt-get install libgsf-1-dev


     ./configure  
      make  
      sudo  make install

Please note that Windows comes with a proprietary version of readpst

# To have OCR capabilities, you need to install Tesseract.

On Ubuntu:

    sudo apt-get install tesseract-ocr

Currently, there is no OCR capability in Windows