# Processing parameters

There is a default.freeeed.properties parameter file, which is always read by the program when it runs.

The file's values can be overwritten by using the -param_file option.
For example, if you run your program like this:

`java -jar dist/FreeEed.jar -param_file my.freeeed.properties`

then `my.freeeed.properties` should contain your parameters.

Command-line parameters overwrite all parameters read from parameter files.

**As of version 2.0, most former parameters like -stage, -process local, and -input have been moved to the parameter file.**

