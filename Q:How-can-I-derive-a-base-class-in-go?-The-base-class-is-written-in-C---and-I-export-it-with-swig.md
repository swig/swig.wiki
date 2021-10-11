Say my C++ code defines a base class as below:

```c++
// BaseCase.h
class BaseCase
{
public:
    BaseCase() {}
    virtual ~BaseCase() {}
    BaseCase(const BaseCase& rhs) {
        m_caseName = rhs.m_caseName;
    }

public:   // ← guessing this is a typo of 'private'?
    string m_caseName;
};
```

I use SWIG to generate golang bindings from my interface file, which wraps `BaseCase`:

```swig
// swig.i
%module(directors="1") baseCase

%{
  #include "BaseCase.h"
%}

%include "std_string.i"
%include "std_map.i"

%feature("director") BaseCase;
%include "BaseCase.h"
```

Now, I want to use write a class derived from `BaseCase` in golang. How could I finish this job?
Anyone have done this before? Ask for help. Thanks all.

\- (Submitted by **@[ZHENGYUN01](https://github.com/ZHENGYUN01)**.)