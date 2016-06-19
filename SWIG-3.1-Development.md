# SWIG 3.1 Development
This page is for adding ideas for improvements to the next major SWIG release (SWIG-3.1). SWIG is a volunteer project, so if you have an idea, please volunteer to implement it or find a contributor who can, otherwise it is unlikely to be coded up.

The list of improvements earmarked for SWIG-3.1 are labelled with the [swig-3.1 milestone](https://github.com/swig/swig/milestones/swig-3.1). These are issues or pull requests that introduce too much change for the 3.0.x release series.

The major features for swig-3.1 are covered below.
## Doxygen documentation
C#, Java, Python [#170](https://github.com/swig/swig/pull/170) [gsoc-2012-doxygen](https://github.com/swig/swig/tree/gsoc2012-doxygen). This has currently been reviewed by wsfulton, but could do with tidying up and formatting correctly. Introduces a dependency on the STL.

NB: As of 2016-06-13 @vadz is working on merging [the latest version](https://github.com/vadz/swig/tree/doxygen/) of this branch with the (almost) latest master, please contact or post to the list to avoid work duplication.

## Minimum Python version support
The minimum version of Python to be supported will change and is discussed in [#701](https://github.com/swig/swig/issues/701).

## Simplifying Python options
There are over 50 command line options for the Python module. The plan is to drastically reduce these. A lot of the reduction will be possible by removing the minimum version of Python supported. The default set of options could be the same as when the optimization flag, ```-O```, is used in swig-3.0.x. The first step towards making this work requires the Python test-suite to support ```-O``` in swig-3.0.x.

This branch: https://github.com/mromberg/swig/tree/optimize
contains all the pull requests for getting -O to pass all tests.  The individual fixes are done as separate pull requests (which have comments and discussion).  The pull requests are [#724], [#721], [#718] and [#711].

TODO: list all Python options and which ones will be kept.

## Better standard containers typemaps for Java
C++ standard containers don't look neither like C++ nor Java containers in Java wrappers, there are several planned improvements to them, see [this comment](https://github.com/swig/swig/pull/670#issuecomment-219358916)