First of all, there is a default.freeeed.properties parameter file, which is always read by the program when it runs. 

Secondly, you can overwrite its values by using the -param_file option, and giving your additions there.
For example, if you run your program like this:

`java -jar dist/FreeEed -process local -param_file my.freeeed.properties`

then `my.freeeed.properties` should contain your parameters.

Thirdly, command-line parameters overwrite all parameters read from parameter files.

_**Notes on available parameters:**_

`input=(my file directory)` tells the program to pick up for staging all files from this directory. You can have multiple `input` parameters, for example,

`input=(my file directory)`<br>
`input=(my other file directory)`

and they will all be treated as a single data source for a single custodian. The name of this custodian is given as

`custodian=Tom Peters`

For more data source, you can have `input1, input2`, and so on, structured in the same way (there can be multiple `input1` for example). Corresponding to these, you will have `custodian1`, `custodian2`, etc.