`rsed` has two input elements, an `rsed` script and a text file. The script is typically the first positional argument as in 

    rsed script.rsed < inputFile

The input file may also be specified via a command line parameter

    rsed script.rsed -input inputFile
or 
    rsed script.rsed -input=inputFile

When the `-input` parameters is used, then `rsed` may optionally read the script from standard in

    rsed -input=inputfile -script_in < script.rsed

This is particularly useful for invoking rsed via a script. For example

     rsed -input=inputfile -script_in << "EndScript"
     ... the rsed script 
     EndScript 

Not that in the bash shell, enclosing the end of input sentinel in double quotes suppresses 
shell variable substitution which can be important as `rsed` shares a similar syntax for variables. 