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

- The XML source file: `-inputfile "File Name.xml"`
- The XSLT file to use: `-xsltfile "File Name.xslt"`
- The XSLT arguments: `-xsltargs "foo,,bar;usegeneric,,no"`
- The output file: `-outputfile "Output.txt"`
- Use postprocessing: `-runpostprocessor`
- Postprocesser: `-postprocessor "File Name.bat`"