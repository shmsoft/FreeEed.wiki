# FreeEed quick start

### Save yourself the trouble and ask for a VM  
* Write to mark@scaia.ai

### To run the program on Windows, Mac, Linux

1. Go to the [here](https://shmsoft.s3.amazonaws.com/releases/freeeed_complete_pack-9.3.6.zip), download the complete pack  
2. Unzip
3. Run start_all.bat in Windows, start_all.sh in Mac or Linux
 
Optional
* [Demo in Linux](https://github.com/shmsoft/FreeEed/blob/mark/doc/FreeEed-demo.md)
* [Demo in Windows](https://us02web.zoom.us/rec/share/7nXXprdCr0mZICALrV1HRmPD4K8jRDg_JJAAqW-8vkmOd-3L_pOluQfQ0TZ-s7IY.0ZW-gPun-2dsYGzB)
* On AWS with RDP
  * ssh -i yourkey.pem ubuntu@<new_public_ip>
  * sudo passwd ubuntu <then your RDP password>
### Process data

* We suggest first running through the provided sample project to verify the install
* Open the provided sample project
* Stage the data: Process -> Stage
* Process it locally: Process -> Process Locally

### See the results

* Open the output folder: Review -> Open output folder
* Check the metadata.csv files, containing all processed documents and their metadata
* The native.zip, containing the original native files, text, and exceptions

### Review
* Open "Review" from the Player

