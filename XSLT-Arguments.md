# Introduction
The software allows arguments to be passed to the XSLT transform.  Enter them into the XSLT Arguments entry using the syntax rules below.

# Using XSLT Arguments
The syntax rules are:
- Each set of arguments should be separated by a semicolon.
- An argument set has three parameters, separated by a comma:\
`name,namespaceUri,parameter`

So the string: `foo,,bar;usegeneric,,no`

Gets turned into two parameters:\
`foo=bar`\
`usegeneric=no`
