First of all, there is a default.freeeed.properties parameter file, which is always read by the program when it runs. You can consult this file to find out what processing parameters are available.

Secondly, you can overwrite its values by using the -param_file option, and giving your additions there.
For example, if you run your program like this:

`java -jar dist/FreeEed -process local -param_file my.freeeed.properties`

then `my.freeeed.properties` should contain your parameters.