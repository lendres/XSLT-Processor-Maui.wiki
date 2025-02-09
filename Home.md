# An XSLT Processor
## Introduction
A simple application for processing with XSLT.  Features include:
- Passing arguments to the XSLT transformer.
- Run a command after the processing is complete.  This can be used for additional processing, opening the output, et cetera.
- Accepts command line arguments.

This application is largely just a user interface to the .Net class `XslCompiledTransform` with the option to run a script afterward.

## Using XSLT Arguments
To provide arguments to the XSLT file to use during the transform, 

The syntax rules are:
- Each set of arguments should be separated by a semicolon.
- An argument set has three parameters, separated by a comma:\
`name,namespaceUri,parameter`

So the string: `foo,,bar;usegeneric,,no`

Gets turned into two parameters:\
`foo=bar`\
`usegeneric=no`

## Postprocessing
The software allows for a command to be run after the transformation is complete.  The command must be "self-contained".  That is, it should execute without any further input.  The typical use case for this would be a batch file.

## Using Command Line Arguments
The software can be started with command line arguments to populate values and run the transformation.  The command line argument options are listed below.

- `-inputfile` or `-i` Specifies the XML source file.  Example: `-inputfile "File Name.xml"`
- `-outputfile` or `-o` Specifies the output file.  Example: `-outputfile "Output.txt"`
- `-xsltfile` or `-t` Specifies the XSLT file to use. Example: `-xsltfile "File Name.xslt"`
- `-xsltargs` or `-a` Specifies the XSLT arguments.  Example: `-xsltargs "foo,,bar;usegeneric,,no"`
- `-runpostprocessor` or `-rpp` Specifies that postprocessing should **not** be used.  Example: `-runpostprocessor`
- `+runpostprocessor` or `+rpp` Specifies that postprocessing **should** be used.  Example: `+runpostprocessor`
- `-postprocessor` or `-pp` Specifies the postprocesser to use.  Example: `-postprocessor "File Name.bat"`
- `-run` or `-r` Specifies that the transformation processing should be run immediately.  All input must be valid and there cannot be any command line argument errors.  This command cannot be combined with the `-exit` command.  Example: `-run`
- `-exit` or `-e`  Specifies that the transformation processing should be run immediately and then **the software should close itself**.  All input must be valid and there cannot be any command line argument errors.  This command cannot be combined with the `-run` command (using this command implies the `-run` command).  Example: `-exit`