# Introduction
The software can be started with command line arguments to populate values and run the transformation.  The command line argument options are listed below.

# Using Command Line Arguments
The arguments below can be supplied to the software from the command line.  As few or many as desired can be supplied.  The only exception is if the `-run` or `-exit` commands are used.  If these commands are used, all required input must be supplied through some combination of the command line and the internal memory.

- `-inputfile` or `-i` Specifies the XML source file.  Example: `-inputfile "File Name.xml"`
- `-outputfile` or `-o` Specifies the output file.  Example: `-outputfile "Output.txt"`
- `-xsltfile` or `-t` Specifies the XSLT file to use. Example: `-xsltfile "File Name.xslt"`
- `-xsltargs` or `-a` Specifies the XSLT arguments.  Example: `-xsltargs "foo,,bar;usegeneric,,no"`
- `-runpostprocessor` or `-rpp` Specifies that postprocessing should **not** be used.  Example: `-runpostprocessor`
- `+runpostprocessor` or `+rpp` Specifies that postprocessing **should** be used.  Example: `+runpostprocessor`
- `-postprocessor` or `-pp` Specifies the postprocesser to use.  Example: `-postprocessor "File Name.bat"`
- `-run` or `-r` Specifies that the transformation processing should be run immediately.  All input must be valid and there cannot be any command line argument errors.  This command cannot be combined with the `-exit` command.  Example: `-run`
- `-exit` or `-e`  Specifies that the transformation processing should be run immediately and then **the software should close itself**.  All input must be valid and there cannot be any command line argument errors.  This command cannot be combined with the `-run` command (using this command implies the `-run` command).  Example: `-exit`
## Errors
If commands or arguments are passed to the software that are not valid, an error screen will appear on start up.  Press the `Close` button to continue to the main screen.  Correct any issues and manually run.  Or close the software and correct the command line errors.

![image](https://github.com/user-attachments/assets/df16d8cc-3e6d-4801-a015-6659838b0183)
