# An XSLT Processor
## Introduction
A simple application for processing with XSLT.  Features include:
- Passing arguments to the XSLT transformer.
- Run a command after the processing is complete.  This can be used for additional processing, opening the output, et cetera.
- Accepts command line arguments.

This application is largely just a user interface to the .Net class `XslCompiledTransform` with the option to run a script afterward.