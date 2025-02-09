# Introduction
The software provides the option to call a command after the transformation is complete.  Example use cases of this would be to open the output file for reviewing or to run LaTeX processing on the output file.

# Using Postprocessing
The postprocessing command must be "self-contained".  That is, it should execute without any further input.  The typical use case for this would be a batch file that runs further commands.

Check the `Run Postprocesing` box and enter the path to the postprocessor in the entry box.  After the transform is complete, this command will be executed.