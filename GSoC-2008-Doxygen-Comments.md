Comment "Translator" for SWIG
=============================

*by Cheryl Foil*

Abstract
--------

This project is an implementation of SWIG's proposed Source Code Documentation Comment "translator".

**Using source code documentation comments**
C/C++ code is often documented using plain C/C++ comments within the code, or nowadays, Doxygen is pretty much the de-facto tool for documenting C++ code. Many of the target languages also have their standard way of generating documentation for the code, eg JavaDoc is used for Java, POD for Perl, PythonDoc for Python etc. An approach is required to parse these documentation comments within the C/C++ header files and use them to document the target language wrapper classes/functions in an easy and intuitive way.
I will be modifying the SWIG C/C++ parser to add the comments into the parse tree so that each target language module can use them as required. The language modules I will be implementnig are JavaDoc for Java and PythonDoc for Python.

Overview and Motivation
-----------------------

I chose to apply for SWIG because my Software Engineering class made use of it to interface to a C++ implementation of the SURF and SIFT image recognition algorithms. My desire for this particular choice of projects grew from my previous experiences, respect for good documentation, and high level of interest from the SWIG community for this feature. I hope to gain a good deal of working knowledge concerning parsing tools, the internals of SWIG, and the means and methods to documentation tools, as well as (finally) become familiar with the Open Source community :)

Personal Information
--------------------

I am a rising senior at the College of William and Mary in Williamsburg, VA with a double major in Computer Science and Psychology. In my spare time I love video games and baking. I am best with C and Java, but I look forward to honing my skills with C++ and Python. I have some academic experience with parsing and language theory, and I look forward to putting a lot of theoretical knowledge to practical use!

Tentative Timeline
------------------

### Milestone 1

Become useful with Bison
Begin considering what cases I do/do not want to cover
Analyze target documentation languages to find common type conceptions (such as @author)

### Milestone 2

Develop the grammar rules and other precursors needed to parse an entire comment "blurb" as one entity (such as all comments above a specific function)
Create Test Cases for the various forms that exist for C/C++/Doxygen comments.

### Milestone 3

Generate the parsed comment "blurbs" into the proxy file.

### Milestone 4

Create Grammar comments for parsing specific entities of a comment, such as @param
Deal with less standard cases such as comments next to variables
Consider a means to catch rogue comments

### Milestone 5

Reproduce the parsed comments into the proxy file
Ensure everything I plan to catch is caught

### Milestone 6

JavaDoc Module Development

### Milestone 7

PythonDoc Module Development

