Cpp0x Support For Swig
======================

SVN branch
----------

branches/gsoc2009-matevz

Summary
=======

Although the C++0x standard hasn't been fully defined yet and GCC doesn't support the new language, users will definitely want Swig to support new features once the standard is defined and a working compiler is out.

I will thoroughly study the new features introduced in C++0x and create a detailed list of changes Swig needs to support and might pose a problem in the future.

Currently, these are (can be part of header files Swig needs to parse):

     * double ended brackets for templates,
     * rvalues,
     * auto keyword,
     * concepts,
     * variadic templates,
     * stronlgy typed enumerations,
     * defaulting/deleting built-in functions;

I would also enhace Swig to use the new function and classes in C++0x standard library:

     * tuples,
     * use nullptr instead of 0,
     * hash tables,
     * initializer list;

First I will dig into the current Swig C++ code and look for the parts that need to be changed (any new Swig calls in .i files needed?). Next I'll discuss the needed changes/new parts with my mentor and implement them. I will have 3 milestones: the first alpha implementing at least half of the new C++ syntax without any additions to the std library, the second beta open to public supporting most of the new C++ syntax and some new library additions and the third one - the final release covering all additions to C++.

At the end I hope to make any C++0x code syntactically and semantically parsable and compilable by Swig.

Implementation timeline
-----------------------

     * 2nd half of May - digging into Swig code and support for C++, defining specific c++0x features that need to be implemented
     * 1st half of June - design of syntax changes and standard library changes, discussing with mentors
     * 2nd half of June - beginning work of syntax changes, add stubs for all the new keywords
     * 1st half of July - implementation, Milestone 1: implement at least half of the C++ syntax changes, unknown C++0x keywords should be ignored
     * 2nd half of July - implementation of support for new standard library classes
     * 1st half of August - Milestone 2: public beta release, time for testing, polishes and fixes
     * 2nd half of August - Milestone 3: final release

Weekly reports
==============

5th July - 12th July 2009
-------------------------

     * Added support for 'extern' explicit template instantiation without using the compiler translation unit. R11385
      * Added testcase cpp0x_template_explicit.i. R11386
     * Test cases work:
      * Fixed correct module names for the test cases.
      * All operators are public so the Python code gets generated.
      * Add Python test cases! [TODO]

28th June - 4th July 2009
-------------------------

     * Added support for custom string start/end delimiters. R11328
     * Added support for static_assert. R11369
       * Added terminal STATIC_ASSERT and tokens cpp_static_assert to Swig parser.
       * Added testcase cpp0x_static_assert.i

21th June - 27th June 2009
--------------------------

     * Introduced new symbol CXXFLAGS to configure.in and Examples/Makefile?.in. R11321
      * Use CXXFLAGS instead of CFLAGS when compiling C++ test cases
      * Added "-std=c++0x" flag to GCC compiler
     * Added support for constexpr. R11322
      * Added keyword "constexpr" and terminal CONSTEXPR to Swig parser.
      * Added testcase cpp0x_constexpr.i
     * Added support for explicit conversion operators. R11323
      * Added testcase cpp0x_explicit_conversion_operator.i
     * Added support for raw string literals and fixed support for wide strings. R11327
      * Added support for unicode strings starting with u", u8" and U".
      * Fixed support for wide strings starting with L".
      * Added testcase cpp0x_raw_string_literals.i.

14th June - 20th June 2009
--------------------------

     * C++0x features study.
     * Compilation of GCC 4.4 to test the new features.

7th June - 13th June 2009
-------------------------

     * Exams...

30th May - 6th June 2009
------------------------

     * Added support for the new right angle brackets in C++0x. R11245, R11248
      * Added test case pp0x_template_double_brackets.i.
      * Added CPP0X_TEST_CASES and CPP0X_TEST_BROKEN directive to common.mk.

23th May - 30th May 2009
------------------------

     * Added branch gsoc2009-matevz. R11243

C++0x
=====

Wikipedia article: <http://en.wikipedia.org/wiki/C%2B%2B0x>

Rvalue reference and move semantics
-----------------------------------

Generalized constant expressions \[done\]
-----------------------------------------

In C++0x you can define functions as constant expressions. Functions need to return constant value in form "return expr", where expr is a constant expression.
A keyword "constexpr" is introduced for this. eg.: constexpr int getNumber() { return 5; } const int MY\_CONSTANT = getNumber();

Constants are treated as normal variables in interpreted languages because they are not compiled into the executable. Java "final" constants are defined runtime as well. C++ constants need to be declared in the header file and defined in the implementation file, so swig doesn't need to know about the constant values when parsing the header file.

done: Support for constexpr keyword was introduced in R11322. Testcase is named cpp0x\_constexpr. No compilers were known to support constexpr yet, so the testcase was temporarily commented out in common.mk.

Extern template \[done\]
------------------------

Extern template forces the GCC compiler to not instantiate the template in the translation unit at that time. It's a feature specifically aimed at compilers to speed up the compilation process.
done: Added support for 'extern template class std::vector&lt;MyClass&gt;;' in R11385 and testcase cpp0x\_template\_explicit.i in R11386.

Initializer lists \[proposal/TODO\]
-----------------------------------

Initializer list is a new type in standard library: std::initializer\_list&lt;&gt;. New symbols {} are introduced for the initializer lists.
One can now use:

     class A {
     public:
       A( std::initializer_list<int> );
     };

     A a1 = {1,2,3,4};

Languages like Java, C\# and Python already support direct creation of lists natively.

PROPOSAL: Treat initializer list as an ordinary list. If two constructors with the same type exist then (eg. A(std::list) and A(std::initializer\_list)), report an error (user should explicitly choose the constructor he prefers).--&gt;TODO: Add alias typedef std::initializer\_list std::list.

Uniform initialization
----------------------

Type inference
--------------

Range-based for-loop \[ignored\]
--------------------------------

This feature is always present inside the implementation only.

Lambda functions and expressions
--------------------------------

Alternate function syntax
-------------------------

Concepts, Axioms \[TODO\]
-------------------------

In C++ there is a common problem when you use a template in the class which doesn't support all the operations the functions in the class actually do on the type. Compiler errors are usually very long and unreadable. C++0x adds support for the "concepts". The idea is to define what operations and attributes should the template have. In contrast to class inheritance and polimorphism, all lookups are done in compile-time.
Basic syntax (note LessThanComparable instead of "class" or "typename"):

     template<LessThanComparable? T>
     const T& min(const T &x, const T &y) {
       return y < x ? y : x;
     }

Extended syntax (requires conditions are separated with &&, || or !):

     template< typename T> requires LessThanComparable?<T>
     const T& min(const T &x, const T &y) {
       return y < x ? y : x;
     }

Definition of the concepts:

     concept LessThanComparable?< typename T > {
       bool operator<(T,T);
       requires GreaterThanComparable?<T>;
       typename value_type;
       typename reference;
     };

Concept maps allow usage of a specific type:

     template< typename T>
     concept_map InputIterator?<T*> {
       typedef T value_type ;
       typedef T& reference ;
       typedef T* pointer ;
       typedef std::ptrdiff_t difference_type ;
     };

Concept maps can act as mini-types, with function definitions and other constructs commonly associated with classes:

     concept Stack< typename X> {
       typename value_type;
       void push(X&, const value_type&);
       void pop(X&);
       value_type top(const X&);
       bool empty(const X&);
     };

     template< typename T>
     concept_map Stack<std::vector<T> > {
       typedef T value_type;
       void push(std::vector<T>& v, const T& x) { v.push_back(x); }
       void pop(std::vector<T>& v) { v.pop_back(); }
       T top(const std::vector<T>& v) { return v.back(); }
       bool empty(const std::vector<T>& v) { return v.empty(); }
     };

Axioms are a facility pertaining to concepts supplied by C++0x to express the semantic properties of concepts. For example, the concept Semigroup can be defined with an axiom Associativity as:

     concept Semigroup< typename Op, typename T> : CopyConstructible?<T> {
       T operator()(Op, T, T);

       axiom Associativity(Op op, T x, T y, T z) {
         op(x, op(y, z)) == op(op(x, y), z);
       }
     };

Axioms are more like hints to the compiler to speed-up the process of compilation.

TODO: Add keywords "concept", "concept\_map" and "axiom" to Swig. Examine the C++ templating code in Swig, if any changes are necessary.

Object construction improvement \[TODO\]
----------------------------------------

This feature allows classes constructors to call other constructors with different arguments (similar to Java and C\# behaviour).
The syntax is as follows:

     class SomeType? {
      int number;

     public:
       SomeType?(int newNumber) : number(newNumber) {}
       SomeType?() : SomeType?(42) {}
     };

Also when using the inheritance, the feature introduces inheritance of all superclass constructors without being defined separately in the inherited class:

     class BaseClass? {
     public:
       BaseClass?(int iValue);
     };

     class DerivedClass? : public BaseClass? {
       public:
       using BaseClass?::BaseClass?; // Adds DerivedClass?(int) constructor
     };

Swig already correctly parses the given code. The object construction itself is only part of the implementation.

TODO: Add the baseclass constructors to the inherited class when using keyword 'using &lt;className::constructorName&gt;' as seen in the last example.

Null pointer constant \[ignored\]
---------------------------------

nullptr is part of the standard library.
It's defined as typedef decltype(nullptr) nullptr\_t;

nullptr\_t is defined in &lt;cstddef&gt;.

As far as the C++ is compatible with 0 as the pointer value, swig values will work for the C++. And the other way around, nullptr behaves as the ordinary pointer (false, if empty, true, if not empty), so it's ok for swig to compare it.

Strongly typed enumerations \[TODO/proposal\]
---------------------------------------------

C++0x introduces a new syntax for strongly typed enum declaration:
     enum class Enumeration {
      Val1,
      Val2,
      Val3 = 100,
      Val4 /* = 101 */
     };

Typing if (Val4 == 101) will result in compilation error.

The enum itself can now be explicitely of type int, long, unsigned int etc.:

     enum class Enum2 : unsigned int {Val1, Val2};

And it can be forward declared as well:

     enum Enum1;                   //Illegal? in C++ and C++0x; no size is explicitly specified.
     enum Enum2 : unsigned int;    //Legal? in C++0x.
     enum class Enum3;             //Legal? in C++0x, because enum class declarations have a default type of "int".
     enum class Enum4: unsigned int; //Legal? C++0x.
     enum Enum2 : unsigned short;  //Illegal? in C++0x, because Enum2 was previously declared with a different type.

TODO: Add syntax 'enum class &lt;name&gt;' and forward declarators 'enum &lt;name&gt; : inherited type' or 'enum class &lt;name&gt; : inherited type'. proposal: See how Python compares the two enums. IMO we should leave the behaviour as it is now (so you can compare anything to anything as integers). What are Python values of Enum2, if Enum2 is of type unsigned int using the current Swig code? Do they start from 0 on as they should?

Angle bracket \[done\]
----------------------

Support for right angled brackets was implemented using the following article as a base: <http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1757.html>
done: We added support for angle brackets in R11245. We chose the preferred "Approach 1". We also added a testcase named cpp0x\_template\_double\_brackets.i.

Explicit conversion operators \[done\]
--------------------------------------

This is used when converting one type to another (eg. if (myObject) {}, where myObject is your custom class converted to bool).
Requires both operator and function overloading which is not supported in any target language (eg. python, php).

done: Swig already supports the keyword "explicit" for function types as well. Added test case cpp0x\_explicit\_conversion\_operators.i in R11323.

Template typedefs
-----------------

Unrestricted unions
-------------------

Variadic templates
------------------

New string literals \[done\]
----------------------------

Beside the implementation, the new C++0x Unicode and custom delemiter constants can occur in templates in the header file.
done: Added symbols 'u', 'u8' and 'U' to mark the beginning of the UTF string in R11327. Also added test case cpp0x\_raw\_string\_literals.

done: Added R"DELIMITER\[, \]DELIMITER" for a custom delimiter for the beginning/end of the string. R11328

bug: If triple """ occurs in the custom delimitered string, a C++ preprocessor fails to parse it. See Source/Preprocessor/cpp.c.

User-defined literals \[TODO\]
------------------------------

C++ has different suffix literals. eg. 12.5f marks the number 12.5 as float.
C++0x allows user to define his own suffix for the strings always starting with the underscore (\_). eg. int a = "hello"\_mySuffix;

The syntax is similar to other operator overloading functions:

     OutputType? operator "" _mySuffix(const char * string_values);

The null terminated const char\* is the string between the "". The \_mySuffix is the name of the suffix operator. And the OutputType is the outputType the operator returns.

Other forms are:

     OutputType? operator "" _mySuffix(const char * string_values, size_t num_chars);
     OutputType? operator "" _mySuffix(const wchar_t * string_values, size_t num_chars);
     OutputType? operator "" _mySuffix(const char16_t * string_values, size_t num_chars);
     OutputType? operator "" _mySuffix(const char32_t * string_values, size_t num_chars);
     OutputType? operator "" _mySuffix(int value); /* cooked version - ie. atoi() of string */

Another possibility is to use variadic templates:

     template<char...> OutputType? operator "" _mySuffix();
     OutputType? someVariable = "1234"_mySuffix;

This instantiates the literal processing function as operator""\_Suffix&lt;'1', '2', '3', '4'&gt;. In this form, there is no terminating null character to the string. The main purpose to doing this is to use C++0x's constexpr keyword and the compiler to allow the literal to be transformed entirely at compile time, assuming OutputType is a constexpr-constructable and copyable type, and the literal processing function is a constexpr function.

TODO: When parsing the end of the string, allow the parser to find something behind until the whitespace or a semicolon occurs.

TODO: Check, if swig correctly parses the operator ""\_mySuffix(); function.

Thread-local storage \[TODO\]
-----------------------------

New C++0x introduces keyword "thread\_local" which marks the following variable dynamically located depending on the current thread when using the address-of (&) operator.
Syntax:

     struct A {
       thread_local int val;
     };

TODO: Add "thread\_local" keyword to Swig (conflicts with static).

Defaulting/deleting of standard functions on C++ objects \[Proposal\]
---------------------------------------------------------------------

C++ automatically creates default constructor with empty parameters, copy constructor, operator= and destructor for any class. Sometimes user wants to explicitly remove one of them or enable them (eg. default constructor with empty parameters doesn't work any more, if any other constructor is defined).
Words "default" and "delete" are introduced. The syntax is similar to declaration of pure virtual function:

     struct NonCopyable? {
       NonCopyable? & operator=(const NonCopyable?&) = delete; /* Removes operator= */
       NonCopyable?(const NonCopyable?&) = delete; /* Removed copy constructor */
       NonCopyable?() = default; /* Explicitly allows the empty constructor */
       void *operator new(std::size_t) = delete; /* Removes new NonCopyable? */
     };

User has the ability by using keyword delete to disallow calling of any function in the class.

     struct A1 {
       void f(int i);
       void f(double i) = delete;  /* Don't cast double to int. Compiler returns an error */
     };

     struct A2 {
       void f(int i);
       template<class T> void f(T) = delete; /* Only accept int */
     };

Proposal: Add keywords "= delete" and "= default" to Swig. I would ignore the functions marked as "= delete" and "= default" in the preprocessor. The copy constructors and other default functions are automatically generated anyway. And functions marked as delete should never be used and are not defined anywhere.

Type long long int \[ignored\]
------------------------------

Type long long int is an integer type that has at least 64 useful bits. C99 added it to its standard, but the C++ didn't adopt it until C++0x. Most C++ compilers supported it though.
Swig already parses the C code including the long long type.

Static assertions \[done\]
--------------------------

static\_assert() can be used at class scope as well eg.:
     template <typename T>
     struct Check {
      static_assert(sizeof(int) <= sizeof(T), "not big enough");
     };

done: "static\_assert()" is added in R11369. It is not part of the actual class or struct. Added test case cpp0x\_static\_assert.

Allow sizeof to work on members of classes without an explicit object \[ignored\]
---------------------------------------------------------------------------------

C++0x allows calls of sizeof to concrete objects as well:
     struct SomeType? { OtherType? member; };
     sizeof(SomeType?::member); //Does? not work with C++03. Okay with C++0x

Ignored: This change only affects the C library and does not add any additional syntax.

Threading facilities \[ignored\]
--------------------------------

C++0x will add the following classes to the standard library:
     * std::thread
     * std::mutex, std::recursive_mutex
     * std::condition_variable, std::condition_variable_any
     * std::lock_guard, std::unique_lock
     * std::packaged_task

Ignored: No changes to the language itself is made.

Tuple types
-----------

Hash tables \[TODO\]
--------------------

C++0x introduces the "unordered" version of existing types, which in practice work faster than the linear types:
     - unordered set
     - unordered multiset
     - unordered map
     - unordered multimap

Swig uses the "unordered" types exactly the same as the original linear types.

TODO: Add alias for unordered\_set -&gt; set, unordered\_multiset -&gt; multiset, unordered\_map -&gt; map, unordered\_multimap -&gt; multimap.

Regular expressions \[ignored\]
-------------------------------

Two new classes are introduced in C++0x: basic\_regex and match\_results. Both are defined in regex header file.
Ignored: Because the new feature is only part of the stdc++ library, Swig doesn't need to do anything with them.

General-purpose smart pointers \[TODO/Ignored\]
---------------------------------------------------------------------------------------------------------------------------------------------

This feature deprecates auto\_ptr and adds shared\_ptr, weak\_ptr and unique\_ptr to the standard library.
Ignored: This feature only adds the smart pointers to the standard library and doesn't effect the C++ syntax. TODO: Write a test case which uses all three smart pointers in the class.

Extensible random number facility \[ignored\]
---------------------------------------------

This feature standardize the pseudo random number algorithm (currently, the random number generator was dependent on the platform/compiler). It adds functions linear\_congruential, subtract\_with\_carry and mersenne\_twister and symbols uniform\_int\_distribution, bernoulli\_distribution, geometric\_distribution, poisson\_distribution, binomial\_distribution, uniform\_real\_distribution, exponential\_distribution, normal\_distribution and gamma\_distribution to the standard library.
Ignored: The new feature extends the standardy library only. No changes to Swig needed.

Wrapper reference \[ignored\]
-----------------------------

This feature adds ref() function to standard library (\#include &lt;utility&gt;).
Ignored: This function is only used inside the function block.

Polymorphous wrappers for function objects \[TODO\]
---------------------------------------------------

Two features are introduced:
-   The function template wrapper:

<!-- -->

     function<int ( int, int )> pF;

-   and the function object:

<!-- -->

     struct test {
       bool operator()( short x, short y );
     } car;

TODO: Swig correctly parses the two. Write a testcase and see, if the target language uses them as it should.

Type traits for metaprogramming \[proposal\]
--------------------------------------------

C++0x adds a new header file &lt;type\_traits&gt; which includes helper functions to determine the template type while initializing the object at compile time.
Swig already supports the following code:

     template< int B, int N >
     struct Pow {
      // recursive call and recombination.
      enum{ value = B*Pow< B, N-1 >::value };
     };
     template< int B > struct Pow< B, 0 >  // N == 0 condition of termination.
     {
      enum{ value = 1 };
     };
     int quartic_of_three = Pow< 3, 4 >::value ;

Functions is\_convertible, is\_integral, is\_integral\_const etc. are part of the new header:

     // First way of operating.
     template< bool B > struct algorithm {
       template< class T1, class T2 > int do_it( T1 &, T2 & )  { /*...*/ }
     };
     // Second way of operating.
     template<> struct algorithm<true> {
       template< class T1, class T2 > int do_it( T1, T2 )  { /*...*/ }
     };

     // Instantiating 'elaborate' will automatically instantiate the correct way to operate.
     template< class T1, class T2 > int elaborate( T1 A, T2 B ) {
       // Use the second way only if 'T1' is an integer and if 'T2' is
       // in floating point, otherwise use the first way.
       return algorithm< is_integral<T1>::value && is_floating_point<T2>::value >::do_it( A, B ) ;
     }

Swig already parses the concrete templates.

Proposal: Ignore this feature because none of the scripting languages uses the strong typing as C++ does. Dunno what about Java and .Net. What are their templating capabilities?

Uniform method for computing return type of function objects \[TODO\]
---------------------------------------------------------------------

The template function is introduced: std::result\_of() which depends on decltype:

     template< class Obj >
     class calculus_ver2
     {
      public:
        template< class Arg >
        typename std::result_of<Obj(Arg)>::type operator()( Arg& a ) const
        { 
          return member(a) ;
        }
      private:
        Obj member ;
     } ;

TODO: First implement decltype and try, if result\_of() correctly determines the return type.

