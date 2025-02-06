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

## Using Command Line Arguments
The software can be started with command line arguments to populate values and run 