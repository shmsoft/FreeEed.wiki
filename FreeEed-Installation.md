### Install FreeEed

> Running on a remote Ubuntu machine (e.g. AWS)? First set up the desktop with
> [Run FreeEed over RDP on Ubuntu](https://github.com/shmsoft/FreeEed/wiki/Run-FreeEed-over-RDP-on-Ubuntu),
> then come back here.

* Install Java. [Amazon Coretto](https://aws.amazon.com/corretto/).
  * sudo apt update
  * sudo apt install pst-utils
  * sudo apt install wkhtmltopdf 
  * sudo apt-get install tesseract-ocr
  * sudo apt install nautilus
* On Mac
  * `brew install libpst`
* On Windows
  * Install Java: [Amazon Coretto](https://aws.amazon.com/corretto/).
  * Install Python: [Python](https://www.python.org/downloads/release/python-3128/) (choose Python 3.12)
* Unzip your download 
* Find your folder `freeeed_complete_pack`, and `cd freeeed_complete_pack`
### For AIAdvisor
* `cd python`
* ./how_to_run_first_time.sh
* Add your keys to `.env` in this folder
* cd ..
* `./start_all.sh`
