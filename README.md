![muparser - A fast C++ library that evaluates mathematical expressions at runtime](docs/muparser_title.jpg)

[![GitHub issues](https://img.shields.io/github/issues/beltoforion/muparser.svg?maxAge=360)](https://github.com/beltoforion/muparser/issues)
[![Version](https://img.shields.io/github/release/beltoforion/muparser.svg?maxAge=360)](https://github.com/beltoforion/muparser/blob/master/CHANGELOG)
[![Packaging status](https://repology.org/badge/tiny-repos/muparser.svg)](https://repology.org/project/muparser/versions)

muparser - fast math parser library
===================================

State of the project
--------------------

**Version [2.4.0](https://github.com/beltoforion/muparser/releases/tag/v2.4.0) has been released.** It fixes many bugs and improves security and stability. Please [report any problems](https://github.com/beltoforion/muparser/issues).

The version jump to 2.4 was necessary because of a minor change in the binary interface: one of the bug fixes added a member variable to the bytecode class, which makes the parser object slightly larger. This only matters if you replace the shared library of a C++ program without recompiling the program. It is unlikely that this is a problem for many users, but recompiling is the safe choice. You should not need to change your source code.

muparser is an open source project that has been actively developed and maintained since 2004. It is **stable** and **under active maintenance**. But I consider it feature complete: bug fixes are always welcome, but there will be no new features and no extensions to existing features. 

Over the years, muparser has accumulated a lot of ballast:

- The support for string constants is half-baked.
- The large number of different callback types is hard to maintain.
- The acceleration with OpenMP and the bulk mode is probably hardly used.

That is why I created [muparserx](https://github.com/beltoforion/muparserx) a while ago. I decided to modernize it and build it up so that clients can use it as a replacement for muparser. This is an ongoing project and will be the focus of work going on. The goal is a faster engine with more functionality, more native data types such as matrices and strings, and a simpler internal structure which is still based on the core engine of muparser. It also builds on what I learned from side projects like [muparsersse](https://github.com/beltoforion/muparsersse) and [muparser_experimental](https://github.com/beltoforion/muparser_experimental).

The upcoming version 5 of muparserx will have an optional just in time compiler for maximum performance. It will also understand a MATLAB-like syntax, i.e. `[1 2;3 4] * [5;6]`, and is about [2.4 times as fast as muparser](https://github.com/beltoforion/muparserx/blob/main/Readme.md#speed) for expressions with real numbers:

![Evaluations per second for 150 formulas: muparserx 5 is faster than muparser 2.4.0, even more with its just-in-time compiler, muparserx 4 is slower](docs/muparserx_benchmark.png)

Please take a look at [muparserx](https://github.com/beltoforion/muparserx), it may be the better solution for your project! There is however no need for you to migrate since muparser is not going away anytime soon. I will continue maintaining it.

Contributing
------------

Thank you to [everyone who has contributed](https://github.com/beltoforion/muparser/graphs/contributors) to muparser over the years! I really appreciate every bug report, every fix and every idea. Without you, muparser would not be what it is today.

By now, most of the pull requests I receive come from automated systems and they have spiked sharply since the end of 2026:

![New muparser pull requests per year: 1 to 13 per year until 2025 (none in 2016), 42 in 2026](docs/pull_requests.svg)

![New muparser pull requests in 2026, per month: 10 in November and 23 in December, 0 to 3 in every other month](docs/pull_requests_2026.svg)

I don't mind that, as long as they are solid. But I still have to look at all of them, so please help me by following the short [pull request rules](AGENTS.md): one problem per pull request, as little text as possible, and a test case for every bug fix. This applies to humans and AI agents alike. Thank you!

Change Notes for Revision 2.4.1 (in development)
------------------------------------------------

### Bug Fixes:
  - Issue https://github.com/beltoforion/muparser/pull/213: log2() was inexact for some powers of two (i.e. "log2(536870912)" returned 29.000000000000004), because the quotient of two logarithms was rounded twice.
  - Issue https://github.com/beltoforion/muparser/pull/214: abs(-0) returned -0 (i.e. "atan2(abs(-0),-1)" gave -pi instead of pi). The math functions now use the C++ standard library wherever this gives the same result.
  - The integer parser rounded 0.49999999999999994 to 1 instead of 0, because adding 0.5 was itself rounded.
  - Right shifts in `ParserInt` now preserve the sign ([#215](https://github.com/beltoforion/muparser/pull/215)). In 2.4.0, `(-8) >> 1` returned `2147483644` instead of `-4`.

Change Notes for Revision 2.4.0
-------------------------------

  The release formerly planned as 2.3.6 is now 2.4.0, because the C++ ABI changed (see below).

### ABI Change:
  - The binary interface of the C++ classes changed (https://github.com/beltoforion/muparser/pull/188). Programs using the C++ interface of the shared library must be recompiled. The soname now includes the minor version (libmuparser.so.2.4); patch releases keep the binary interface, a new minor version may change it. The C API (muParserDLL.h) is not affected.
  
### Changes:
  - Issue https://github.com/beltoforion/muparser/issues/161: Added the function HasFun to query the existence of a function under a given name.
  - Issue https://github.com/beltoforion/muparser/issues/93: Added the functions cot() and coth().
  - Issue https://github.com/beltoforion/muparser/issues/164: The unary plus operator is no longer allowed in front of functions.
  - Issue https://github.com/beltoforion/muparser/issues/158: Add callback type multstrfun_type for functions taking a string constant followed by a variable number of numeric arguments (at least one), i.e. printf("x={0}, y={1}", a, b).
  - Issue https://github.com/beltoforion/muparser/pull/197: String literals are scanned in a single pass. Parsing a literal with many escaped quotes no longer takes quadratic time.
  - Issue https://github.com/beltoforion/muparser/pull/205: Numbers are read directly from the expression. Previously the remaining expression was copied once per number.

### Security Fixes:
  - Issue https://github.com/beltoforion/muparser/issues/167: Add additional checks to eliminate possibility of access violations due to malformed expressions. I dont have test cases and do not know whether this issue was exploitable at all but fixing them made sense.
  - Issue https://github.com/beltoforion/muparser/issues/168: ClearConst() now also clears the internal string variable buffer (m_vStringVarBuf) to keep it in sync with the name-to-index map (m_StrVarDef). Previously stale entries accumulated across repeated ClearConst() calls.
  - Issue https://github.com/beltoforion/muparser/pull/170: Several memory safety, undefined behaviour and thread safety fixes, among them a use-after-free in mupRelease, exceptions crossing the C API boundary and data races on static buffers of the C API.
  - Issue https://github.com/beltoforion/muparser/issues/171: ParserInt now throws ecDOMAIN_ERROR instead of causing a signed integer overflow in Add, Sub, Mul, the unary minus and when rounding values that do not fit into an int.
  - Issue https://github.com/beltoforion/muparser/issues/176: ParserInt::IsBinVal performed the bit shift for binary literals in a signed type, triggering sanitizer reports for literals starting with 1.
  - Issue https://github.com/beltoforion/muparser/issues/182: The C API (muParserDLL) no longer crashes when called with a null parser handle or with null string / pointer arguments. Calls with a null handle are ignored and return default values, null arguments are reported through the regular error mechanism (mupError).
  - Issue https://github.com/beltoforion/muparser/pull/183: Fixed a heap over-read in ParserTokenReader::IsOprt when a user defined binary operator of four or more characters was checked near the end of the expression.
  - Issue https://github.com/beltoforion/muparser/pull/184: Eval(int&) and mupEvalMulti ran incomplete bytecode left behind by a failed parse when called again on the same expression, reading past the end of the value stack. Eval(int&) directly after GetUsedVar() now reports undefined variables instead of evaluating them as 0.
  - Issue https://github.com/beltoforion/muparser/pull/186: Fixed data races on the locale shared by all parser instances (SetDecSep, SetThousandsSep, ResetLocale) and on the random number generator of rnd().
  - Issue https://github.com/beltoforion/muparser/pull/188: SetByteCode kept the stack buffer and the number of results of the previously evaluated expression, so evaluating restored bytecode could read past the end of the value stack.
  - Issue https://github.com/beltoforion/muparser/pull/191: A variable factory returning a null pointer defined a variable with a null pointer, so expressions like "a=1" or "sin(a)" crashed with a null pointer access. The parser now reports ecINVALID_VAR_PTR and does not define the variable.
  - Issue https://github.com/beltoforion/muparser/pull/195: GetByteCode returned the incomplete bytecode of a failed parse; restoring it with SetByteCode and evaluating it could read past the end of the bytecode. A failed parse now leaves empty bytecode, which SetByteCode rejects.
  - Issue https://github.com/beltoforion/muparser/pull/206: GetByteCode called after GetUsedVar returned bytecode referencing a dummy value of the parser if the expression has undefined variables. Evaluating it in another parser was a use-after-free. The bytecode is now empty in this case. Bytecode returned after a bulk mode evaluation had the environment of the previously evaluated expression.
  - Issue https://github.com/beltoforion/muparser/pull/209: SetDecSep, SetThousandsSep and ResetLocale created a locale that could refer to freed memory in wide character builds using libc++.

### Bug Fixes:
  - Issue https://github.com/beltoforion/muparser/issues/165: String constants used as function arguments were pushed twice into the internal string buffer.
  - Issue https://github.com/beltoforion/muparser/issues/173: Constant folding of "&&" and "||" compares the operands with zero instead of casting them to int. Results for fractional and out-of-range values now match the evaluation without optimizer.
  - Issue https://github.com/beltoforion/muparser/pull/175: A division by a constant zero was dropped from the bytecode when the optimizer was active (i.e. "asin(3/0)" returned 3). It is now evaluated at run time.
  - Issue https://github.com/beltoforion/muparser/issues/180: Parser::Diff now restores the differentiation variable if the evaluation throws. Previously the variable was left at one of the stencil points.
  - Issue https://github.com/beltoforion/muparser/issues/179: ParserInt read past a "0x" without hex digits and swallowed a following sign (i.e. "5*0x+2" evaluated to 10). Such literals are now rejected with an unexpected token error.
  - Issue https://github.com/beltoforion/muparser/issues/181: The ecUNARY_PLUS_IN_FRONT_OF_FUNCTION error reported an empty token instead of the function name.
  - Issue https://github.com/beltoforion/muparser/pull/189: mupGetVersion, mupGetExpr, mupGetErrorMsg and mupGetErrorToken returned only the first character in wide character builds on Linux and macOS.
  - Issue https://github.com/beltoforion/muparser/pull/190: Fixed an out-of-bounds write in AddVariable of example1.
  - Issue https://github.com/beltoforion/muparser/pull/192: Fixed an out-of-bounds write in Calc of example2 for an input line starting with a null character. The last character of an input without a trailing newline is no longer cut off.
  - Issue https://github.com/beltoforion/muparser/pull/193: ParserInt: The function "if" treated only a condition of 1 as true (i.e. "if(2,7,9)" returned 9). Every nonzero condition is now true, as it is for the ternary operator.
  - Issue https://github.com/beltoforion/muparser/pull/194: A postfix operator following an undefined variable was rejected with an unexpected token error. This affected GetUsedVar() and the first evaluation of an expression whose variables are created by a variable factory.
  - Issue https://github.com/beltoforion/muparser/pull/198: The optimizer returned nan for a product of a variable term and an infinite constant (i.e. "2*a*(1e300*1e300)"), where the evaluation without optimizer returns inf. A factor that is not finite is now multiplied at run time.
  - Issue https://github.com/beltoforion/muparser/pull/199: ParserInt: The operator "^" and the function "sum" returned values outside the integer range (i.e. "2^31" or "sum(2000000000,2000000000)"), and "^" returned fractions for negative exponents. Both now throw ecDOMAIN_ERROR if the result is not an integer that fits into an int.
  - Issue https://github.com/beltoforion/muparser/pull/200: The optimizer returned nan if merging a variable term overflowed (i.e. "(1e308*a+1)*10" for a=0). Such terms are now evaluated at run time. A product of a constant and a variable keeps the sign of zero, i.e. "1/(0*a)" is -inf for a negative a.
  - Issue https://github.com/beltoforion/muparser/pull/201: An expression like "a&&b" was rejected with an unexpected token error if a binary operator "&" was defined. A built in operator now takes precedence over a shorter user defined operator.
  - Issue https://github.com/beltoforion/muparser/pull/202: An error during a bulk mode evaluation terminated the program in builds using OpenMP, i.e. a division by zero in ParserInt. The error is now reported to the caller.
  - Issue https://github.com/beltoforion/muparser/pull/203: ParserInt accepted hex literals above 0x7fffffff, although the value does not fit into an int. They are now rejected with an unexpected token error like decimal literals.
  - Issue https://github.com/beltoforion/muparser/pull/204: The constant _pi had only 12 decimal places when compiled with GCC or Clang.
  - Issue https://github.com/beltoforion/muparser/pull/207: The control characters 1 to 8 were ignored in expressions and control characters in string literals were accepted. Both are now rejected with ecINVALID_CHARACTERS_FOUND. Tabs and line breaks are still allowed.
  - Issue https://github.com/beltoforion/muparser/pull/208: ParserInt: The operator "<<" silently dropped bits if the result did not fit into an int (i.e. "65536 << 16" returned 0). It now throws ecDOMAIN_ERROR.
  - The bulk mode no longer changes the number of OpenMP threads of the calling program. Previously it was limited to 16 for all following parallel regions of the program.
  - A static library built with OpenMP can now be used with find_package(muparser). The client needs a compiler with OpenMP support, use -DENABLE_OPENMP=OFF to build muparser without it.
  - Issue https://github.com/beltoforion/muparser/pull/210: Bulk mode functions without numeric arguments could be defined but not called (i.e. "bulkidx()" was rejected with an unexpected parenthesis error). An empty argument list for a bulk mode function that needs arguments is now reported as ecTOO_FEW_PARAMS, as it is for other functions.
  - Issue https://github.com/beltoforion/muparser/pull/211: rint() returned 1 for 0.49999999999999994 and changed large odd integers such as 4503599627370497, because the addition in floor(v + 0.5) was rounded.
  - Issue https://github.com/beltoforion/muparser/pull/212: asinh() and acosh() returned inf for large arguments such as 1e200, because the square of the argument overflowed. asinh() also returned -inf for large negative arguments such as -100000000 and was inaccurate for small ones.
  - atanh() was inaccurate for small arguments (i.e. "atanh(1e-20)" returned 0), because 1+v was rounded.

### Fixed Compiler Warnings and Errors:
  - Issue https://github.com/beltoforion/muparser/issues/160: Refacturing for better source code compatibility with Fil-C; needlessly "clever" code replaced with a more maintainable version.
    
Change Notes for Revision 2.3.5
-------------------------------

### New Features:
- added a rnd() function
  
### Fixed Compiler Warnings:
- Fix problem with IntelLLVM fast math

### Build System:
- fix for https://github.com/beltoforion/muparser/issues/127 minimum required cmake version set to 3.15
- fix for https://github.com/beltoforion/muparser/issues/132 example1 fails to builds on Windows with mingw gcc
- fix for https://github.com/beltoforion/muparser/issues/147 Build failed with MSVC/C++20

Change Notes for Revision 2.3.4  
-------------------------------

Maintainance Release with updates of the cmake build system.

### Build System:
- cmake is using OpenMP target and setting _UNICODE preprocessor definition

### Fixed Compiler Warnings:
- fix for https://github.com/beltoforion/muparser/issues/117 (sprintf deprecated)

Change Notes for Revision 2.3.3  
-------------------------------
To read the full documentation please go to: http://beltoforion.de/en/muparser.

See Install.txt for installation

### Security Fixes:
The following new issues, discovered by oss-fuzz are fixed: 

* https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=24167 (Abrt)
* https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=24355 (Heap-buffer-overflow READ 8)
* https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=25402 (Heap-buffer-overflow READ 8)

### Bugfixes:
* Fixed a couple of issues for building the C-Interface (muParserDLL.cpp/.h) with wide character support.
* fix for https://github.com/beltoforion/muparser/issues/93
* fix for https://github.com/beltoforion/muparser/issues/94
* fix for https://github.com/beltoforion/muparser/issues/110; new expression size limit is 20000

### Fixed Compiler Warnings:
* Visual Studio: Disabled compiler warning 26812 (Prefer 'enum class' over 'enum') Use of plain old enums has not been deprecated and only MSVC is complaining. 
* Visual Studio: Disabled compiler warning 4251 (... needs to have dll-interface to be used by clients of class ...)  For technical reason the DLL contains the class API and the DLL API. Just do not use the class API if you intent to share the dll accross windows versions. (The same is true for Linux but distributions do compile each application against their own library version anyway)

### Changes:
* Adding manual definitions to avoid potential issues with MSVC
* Adding missing overrides
* Added a new option "-DENABLE_WIDE_CHAR" to CMake for building muparser with wide character support
* export muparser targets, such that client projects can import it using find_package() (https://github.com/beltoforion/muparser/pull/81#event-3528671228)




