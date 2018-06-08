# SWIG 4.0 Development
This page is for adding ideas for improvements to the next major SWIG release (SWIG-4.0). SWIG is a volunteer project, so if you have an idea, please volunteer to implement it or find a contributor who can, otherwise it is unlikely to be coded up.

The list of improvements earmarked for SWIG-4.0 are labelled with the [swig-4.0 milestone](https://github.com/swig/swig/milestones/swig-4.0). These are issues or pull requests that introduce too much change for the 3.0.x release series.

The major features for swig-4.0 are covered below.
## Doxygen documentation
C#, Java, Python [#170](https://github.com/swig/swig/pull/170) [gsoc-2012-doxygen](https://github.com/swig/swig/tree/gsoc2012-doxygen). This has currently been reviewed by wsfulton, but could do with tidying up and formatting correctly. Introduces a dependency on the STL.

NB: As of 2016-06-13 @vadz is working on merging [the latest version](https://github.com/vadz/swig/tree/doxygen/) of this branch with the (almost) latest master, please contact or post to the list to avoid work duplication.

## Python improvements

### Minimum Python version support
The minimum version of Python to be supported is Python 2.7 and Python >= 3.4 (as discussed in [#701](https://github.com/swig/swig/issues/701)).

### Python 3 stable API support
If possible, SWIG should generate code using only stable Python 3 API in order to allow reusing modules produced by it with all the different Python 3.x versions. See [#1009](https://github.com/swig/swig/issues/1009) for more details.

### Simplifying Python options
There are over 50 command line options for the Python module, many of which are essentially undocumented. The plan is to drastically reduce these, and to ensure that the remaining options are actually properly documented. A lot of the reduction will be possible by removing the minimum version of Python supported. The default set of options could be the same as when the optimization flag, ```-O```, is used in swig-3.0.x. The first step towards making this work requires the Python test-suite to support ```-O``` in swig-3.0.x.

### Support for -O in python test-suite
This branch: https://github.com/mromberg/swig/tree/optimize
contains all the pull requests for getting -O to pass all tests.  The individual fixes are done as separate pull requests (which have comments and discussion).  The pull requests are:
- [#724](https://github.com/swig/swig/pull/724) - merged in for swig-3.0.11 release
- [#721](https://github.com/swig/swig/pull/721) - superceded by [86fd5c](https://github.com/swig/swig/commit/86fd5c98583936c4ea25caf341ec30d2379d05e7) and merged in for swig-3.0.11
- [#718](https://github.com/swig/swig/pull/718)
- [#711](https://github.com/swig/swig/pull/711) - superceded by [#730](https://github.com/swig/swig/pull/730) (see below)
- [#730](https://github.com/swig/swig/pull/730) - merged in for swig-3.0.11 release

### Python command line options
| Option  | Description |
| :-------------- | :------------- |
| -interface      | Set the lib name to <lib>  |
| -globals        | Set C global variable name |
| -shadow         | Enable shadow classing |
| -proxy          | Same as -shadow |
| -new_repr       | more verbose __repr__ |
| -newrepr        | Same as -new_repr |
| -old_repr       | less verbose __repr__ |
| -oldrepr        | Same as -old_repr |
| -classptr       | Generate shadow 'ClassPtr' as in older swig |
| -noproxy        | Don't generate proxy classes |
| -noproxyimport  | Don't insert proxy imports derived from %import |
| -keyword        | Use keyword arguments |
| -classic        | classic classes only |
| -cppcast        | C++ casting operators |
| -nocppcast      | No C++ casting operators |
| -outputtuple    | PyTuple for output values |
| -nooutputtuple  | PyList for output values |
| -nortti         | No C++ rtti |
| -threads        | Add thread support |
| -nothreads      | Disable thread support |
| -safecstrings   | Use safer C string mapping |
| -nosafecstrings | Use less safe C string mapping |
| -buildnone      | Py_BuildValue(" ") to obtain Py_None |
| -nobuildnone    | Py_None is Py_None |
| -dirvtable      | pseudo virtual table for directors |
| -nodirvtable    | No pseudo virtual table for directors |
| -fastunpack     | Fast argument unpacking |
| -nofastunpack   | traditional UnpackTuple arg unpacking |
| -fastproxy      | fast proxy for member methods |
| -nofastproxy    | traditional proxy member methods |
| -fastquery      | fast query for types |
| -nofastquery    | traditional query for types |
| -fastinit       | fast init for classes |
| -nofastinit     | traditional init for classes |
| -olddefs        | keep old method definitions |
| -noolddefs      | no old method definitions |
| -castmode       | implicit cast between types |
| -nocastmode     | no implicit casts |
| -extranative    | extra native wraps for STL containers |
| -noextranative  | no extra native wraps for STL containers |
| -modernargs     | "modern" arg packing/unpacking |
| -nomodernargs   | ParseTuple/CallFunction arg packing |
| -aliasobj0      | Alias obj0 with -fastunpack |
| -noaliasobj0    | Don't alias obj0 with -fastunpack |
| -proxydel       | Generate redundant __del__ |
| -noproxydel     | No redundant __del__ |
| -modern         | modern python features only |
| -nomodern       | compatibility code |
| -noh            | No output header |
| -new_vwm        | new value wrapper mode as last resort |
| -newvwm         | Same as new_vwm |
| -O              | Enable optimizations |
| -py3            | Python3 |
| -builtin        | python built-in types |
| -relativeimport | Use relative imports |

### Features supported by python.cxx
This table is incomplete

| Option  | Description |
| :-------------- | :------------- |
| nondynamic | #719 proposes removal |


TODO: list all Python options and which ones will be kept.

## Better standard containers typemaps for Java

Make `std::vector<>` conform to standard Java containers interface, notably allowing convenient iteration over it using the for-each loop: done in [this PR](https://github.com/swig/swig/pull/842).

There are several other planned improvements to standard containers, see [this comment](https://github.com/swig/swig/pull/670#issuecomment-219358916)

## Go changes

`-cgo` is required since Go 1.5, which is two years old now (Go 1.9 is the current release).  Ian says we should make `-cgo` the default in SWIG 4.0 (https://github.com/swig/swig/issues/1055).