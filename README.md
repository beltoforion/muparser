![muparser - A fast C++ library that evaluates mathematical expressions at runtime](docs/muparser_title.jpg)

[![GitHub issues](https://img.shields.io/github/issues/beltoforion/muparser.svg?maxAge=360)](https://github.com/beltoforion/muparser/issues)
[![Version](https://img.shields.io/github/release/beltoforion/muparser.svg?maxAge=360)](CHANGELOG)
[![Packaging status](https://repology.org/badge/tiny-repos/muparser.svg)](https://repology.org/project/muparser/versions)

muparser - fast math parser library
===================================

State of the project
--------------------

**Version [2.4.0](https://github.com/beltoforion/muparser/releases/tag/v2.4.0) has been released.** It fixes many bugs and improves security and stability. See the [changelog](CHANGELOG) for details. Please [report any problems](https://github.com/beltoforion/muparser/issues).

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
