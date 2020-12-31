A base Class written in C++ as below.

`// BaseCase.h
class BaseCase
{
public:
    BaseCase() {}
    virtual ~BaseCase() {}
    BaseCase(const BaseCase& rhs) {
        m_caseName = rhs.m_caseName;
    }

public:
    string m_caseName;
};`

I use swig to export this baseclass with swig.i:

`// swig.i
%module(directors="1") baseCase
%{
 #include "BaseCase.h"
%}
%include "std_string.i"
%include "std_map.i"
%feature("director") BaseCase;
%include "BaseCase.h"`

Now, I want to use write a class derived from BaseCase in golang, How could I finish this job? Anyone have done this before? Ask for help. Thanks all.