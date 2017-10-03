## Multiple installations are pre-built and can be found on [FreeEed.org](http://www.freeeed.org)

# Installation

1. Install Ubuntu
1. Install the latest Java from Oracle/Sun. If you already have Java, it will do.
    sudo apt-get update && sudo apt-get -y upgrade
    sudo apt-get install software-properties-common
    sudo apt-add-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt install oracle-java8-installer
1. Unpack the  zip into the your home folder. 
1. Verify the install by double-clicking on `run_gui.sh`.

To install readpst, download the latest package from here: http://www.five-ten-sg.com/libpst/packages/. 
Unzip and follow the instructions in README. 
Before the build, on Ubuntu you will need

    sudo apt-get install python-dev
    sudo apt-get install libboost-python-dev
    sudo apt-get install libgsf-1-dev

Please note that Windows comes with a proprietary version of readpst

# To have OCR capabilities, you need to install Tesseract.

On Ubuntu:

    sudo apt-get install tesseract-ocr

Currently, there is no OCR capability in Windows