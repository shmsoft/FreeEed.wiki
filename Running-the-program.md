`cd ~/FreeEed`

Package the sample data provided with the project by typing

`java -jar dist/FreeEed.jar -input test-data/01-one-time-test -input test-data/02-loose-files`

This will package two directories coming with the distribution into zip files. It will also tell you where the zip files are - watch the output of the program.

To process in the local mode, run the following command

`java -jar dist/FreeEed.jar -process local` 

*** Note that the output directory (default is test-output/output) must be deleted before processing, 
or else processing will stop.

You will find the output in `test-output/output`. The `output.zip` contains the text and the native files. The other file is a load file. Rename it to `output.csv` and open it with a spreadsheet viewer.
