C target language backend
=========================

Google Summer of Code 2008

*by Maciej Drwal*

Abstract
--------

The aim of the project is to create SWIG module to support ANSI C as a target language. The main motivation for extending SWIG with this feature is to give the developers ability to easily interface C++ libraries from the C code. In addition, the C backend will be useful tool to customize C APIs in automated way, utilizing advanced SWIG features.

Since the layered approach for generating wrappers in SWIG is based on "flattening" classes to collections of C-style functions (in order to perform type conversions, error handling, etc.), and then constructing target language wrappers, many aspects of C wrappers can be introduced fairly straightforward. The main objective of design process is to provide convenient interface to intermediary C functions without high-level abstraction provided by most other language backends. For instance, the constructors, destructors and all class' methods will be called as global functions with pointer to structural object representation as the first argument. The wrappers will also provide different functions for overloaded methods, operators and methods with default argument values. It will be also possible to make the code more robust with additional error checks.

The nature of C module will differ from most other modules, since the C language doesn't provide substitutes for similiar concepts, shared by most high-level programming languages, like inheritance or exception handling, and it doesn't involve any runtime system.

SWIG will become much more versatile tool with C target language module. It will be very useful for projects which make use of both C and C++ languages.

Detailed description
--------------------

### Introduction

The new module introduces -c option switch, which enables the generation of ANSI C wrappers. Then, as usual, wrapper code can be compiled and linked with library, resulting in ready to use dynamically linkable module.

### New module design

The first step will be to figure out the best way to translate high-level C++ concepts into useful and convenient (as much as it's possible) low-level form. A straightforward idea for creating C interface to such example C++ class:

    // file: foo.h
    class Foo {
    public:
     int fun();
     int var;
    private:
     ...
    };

involves wrapping intermediary C-style functions, used for binding in other language backends, into ready to use pure C functions, like this:

    // file: foo_wrap.cxx
    #include "foo.h"

    struct FooObj {
     void * obj;
     // probably some additional info here
    };

    extern "C" {
     struct FooObj * new_Foo() {
      struct FooObj * fo = (struct FooObj *) malloc(sizeof(FooObj));
      fo->obj = (void *) new Foo();
      return fo;
     }

     void delete_Foo(struct FooObj * ptr) {
      delete ((Foo *) ptr->obj);
      free(ptr);
     }

     int Foo_get_var(struct FooObj * ptr) {
      int result = ((Foo *) ptr->obj)->var;
      return result;
     }

     void Foo_set_var(struct FooObj * ptr, int value) {
      ((Foo *) ptr->obj)->var = value;
     }

     int Foo_fun(struct FooObj * ptr) {
      int result = ((Foo *) ptr->obj)->fun();
      return result;
     }
    }

The generated foo\_wrap.cxx is needed only for creating shared/static module of function wrappers. Keep in mind that the above example is very simplified and serves only for illustrative purposes.

To keep the same name for C struct representing C++ class (Foo in the example above), the header file is also generated, and there the FooObj can be "renamed" for Foo (but doesn't have to, as the argument/result names can arbitrary - only function names and argument sizes are defining external functions). This file is not included in foo\_wrap.cxx, it is only intended to serve as interface specification.

    // file: foo_wrap.h
    struct Foo {
     void * obj;
    };
    struct Foo * new_Foo();
    void delete_Foo(struct Foo * ptr);
    int Foo_get_var(struct Foo * ptr);
    void Foo_set_var(struct Foo * ptr, int value);
    int Foo_fun(struct Foo * ptr);

The interface will be kept as simple as possible, to avoid simulating object oriented constructs in procedural language.

When creating wrappers around C libraries, SWIG will provide many ways to improve and customize resulting output, for instance, by adding error checking with the help of %contract or %aggregate\_check directives. More general customizations can be performed with the use of the %feature directive.

### Implementation plan

As a implementation basis, I will use existing backend code, which make use of C-style functions for wrapping (like Python module). I will use hand-written examples of C wrappers as a reference point when designing the details of translation. Also, further research needs to be done, to find out various practical examples of integration of C++ libraries into C code (e.g. GDAL library).

In the first phase the focus will be put into achieving proper wrapping model of simple C++ classes, with overloaded methods, methods with default arguments and methods overriden via inheritance. It will be probably the best to start from getting working interfaces from C to C, then move into C++. Also, the critical part of the beginning stage is to properly map C++ type system into basic C types.

The next step will involve implementing and tuning the translation of more advanced C++ language features, like polymorphism, overloaded operators, etc.

The development process will require a testsuite to be written, in order to assure enough reliability of the new module.

Due to the fact that a lot of code can be reused in the implementation, the project can be finished in the reasonable time of 2-3 months. The development can be continued after the end of GSoC period, when the module can evolve even further.

The detailed implementation plan is as follows (with estimated time for each step in brackets):

-   Short research, to evaluate the best practices of accessing C++ objects in procedural environment. That includes checking available libraries and working code which make use of this approach. As a result of this stage, I will design the C++ to C translation model, and most of the examples which I will use in test cases. \[1 week\]

-   Outline of the new c.cxx module. This stage is focused on C to C wrapping only. Global function and global variable handlers should be written to properly handle C input only. Also first tests needs to be written. \[2 weeks\]

-   Implementation of C++ handlers can begin. Mapping the C++ types to C types. Class, constructor, destructor and method handlers should be written. \[4 weeks, this step can be divided into 4 one-week steps\]

-   Adding the support of minor features. \[1 week\]

-   Intensive testing, bugfixing and documenting. \[2 weeks\]

### About me

I am a MSc student on the faculty of computer science at the Wroclaw University of Technology, Poland. I am interested in compiler design and general systems programming. While working on academic, as well as hobby projects, I have mainly used such programming languages as C, C++ and x86 assemblers. I also have experience using Python and Java. Currently, with the aim of writing master's thesis, I'm working on distributed data mining project, which consists of software running on high performance computational clusters.

