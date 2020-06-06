Ruby is an interpreted, high-level, general-purpose programming language. It was designed and developed in the mid-1990s by Yukihiro "Matz" Matsumoto in Japan.

Ruby is dynamically typed and uses garbage collection. It supports multiple programming paradigms, including procedural, object-oriented, and functional programming. According to the creator, Ruby was influenced by Perl, Smalltalk, Eiffel, Ada, Basic, and Lisp.[14][15]

Early concept
Matsumoto has said that Ruby was conceived in 1993. In a 1999 post to the ruby-talk mailing list, he describes some of his early ideas about the language:[16]

I was talking with my colleague about the possibility of an object-oriented scripting language. I knew Perl (Perl4, not Perl5), but I didn't like it really, because it had the smell of a toy language (it still has). The object-oriented language seemed very promising. I knew Python then. But I didn't like it, because I didn't think it was a true object-oriented language – OO features appeared to be add-on to the language. As a language maniac and OO fan for 15 years, I really wanted a genuine object-oriented, easy-to-use scripting language. I looked for but couldn't find one. So I decided to make it.

Matsumoto describes the design of Ruby as being like a simple Lisp language at its core, with an object system like that of Smalltalk, blocks inspired by higher-order functions, and practical utility like that of Perl.[17]

The name "Ruby"
The name "Ruby" originated during an online chat session between Matsumoto and Keiju Ishitsuka on February 24, 1993, before any code had been written for the language.[18] Initially two names were proposed: "Coral" and "Ruby". Matsumoto chose the latter in a later e-mail to Ishitsuka.[19] Matsumoto later noted a factor in choosing the name "Ruby" – it was the birthstone of one of his colleagues.[20][21]

First publication
The first public release of Ruby 0.95 was announced on Japanese domestic newsgroups on December 21, 1995.[22][23] Subsequently, three more versions of Ruby were released in two days.[18] The release coincided with the launch of the Japanese-language ruby-list mailing list, which was the first mailing list for the new language.

Already present at this stage of development were many of the features familiar in later releases of Ruby, including object-oriented design, classes with inheritance, mixins, iterators, closures, exception handling and garbage collection.[24]

Early releases
Following the release of Ruby 0.95 in 1995, several stable versions of Ruby were released in the following years:

Ruby 1.0: December 25, 1996[18]
Ruby 1.2: December 1998
Ruby 1.4: August 1999
Ruby 1.6: September 2000
In 1997, the first article about Ruby was published on the Web. In the same year, Matsumoto was hired by netlab.jp to work on Ruby as a full-time developer.[18]

In 1998, the Ruby Application Archive was launched by Matsumoto, along with a simple English-language homepage for Ruby.[18]

In 1999, the first English language mailing list ruby-talk began, which signaled a growing interest in the language outside Japan.[25] In this same year, Matsumoto and Keiju Ishitsuka wrote the first book on Ruby, The Object-oriented Scripting Language Ruby (オブジェクト指向スクリプト言語 Ruby), which was published in Japan in October 1999. It would be followed in the early 2000s by around 20 books on Ruby published in Japanese.[18]

By 2000, Ruby was more popular than Python in Japan.[26] In September 2000, the first English language book Programming Ruby was printed, which was later freely released to the public, further widening the adoption of Ruby amongst English speakers. In early 2002, the English-language ruby-talk mailing list was receiving more messages than the Japanese-language ruby-list, demonstrating Ruby's increasing popularity in the non-Japanese speaking world.

Ruby 1.8
Ruby 1.8 was initially released August 2003, was stable for a long time, and was retired June 2013.[27] Although deprecated, there is still code based on it. Ruby 1.8 is only partially compatible with Ruby 1.9.

Ruby 1.8 has been the subject of several industry standards. The language specifications for Ruby were developed by the Open Standards Promotion Center of the Information-Technology Promotion Agency (a Japanese government agency) for submission to the Japanese Industrial Standards Committee (JISC) and then to the International Organization for Standardization (ISO). It was accepted as a Japanese Industrial Standard (JIS X 3017) in 2011[28] and an international standard (ISO/IEC 30170) in 2012.[29][30]

Around 2005, interest in the Ruby language surged in tandem with Ruby on Rails, a web framework written in Ruby. Rails is frequently credited with increasing awareness of Ruby.[31]

Ruby 1.9
Ruby 1.9 was released on Christmas Day in 2007. Effective with Ruby 1.9.3, released October 31, 2011,[32] Ruby switched from being dual-licensed under the Ruby License and the GPL to being dual-licensed under the Ruby License and the two-clause BSD license.[33] Adoption of 1.9 was slowed by changes from 1.8 that required many popular third party gems to be rewritten.

Ruby 1.9 introduces many significant changes over the 1.8 series.[34] Examples:

block local variables (variables that are local to the block in which they are declared)
an additional lambda syntax: f = ->(a,b) { puts a + b }
an additional Hash literal syntax using colons for symbol keys: {symbol_key: "value"} == {:symbol_key => "value"}
per-string character encodings are supported
new socket API (IPv6 support)
require_relative import security
Ruby 1.9 has been obsolete since February 23, 2015,[35] and it will no longer receive bug and security fixes. Users are advised to upgrade to a more recent version.

Ruby 2.0
Ruby 2.0 added several new features, including:

method keyword arguments,
a new method, Module#prepend, for extending a class,
a new literal for creating an array of symbols,
new API for the lazy evaluation of Enumerables, and
a new convention of using #to_h to convert objects to Hashes.[36]
Ruby 2.0 is intended to be fully backward compatible with Ruby 1.9.3. As of the official 2.0.0 release on February 24, 2013, there were only five known (minor) incompatibilities.[37]

It has been obsolete since February 22, 2016,[38] and it will no longer receive bug and security fixes. Users are advised to upgrade to a more recent version.

Ruby 2.1
Ruby 2.1.0 was released on Christmas Day in 2013.[39] The release includes speed-ups, bugfixes, and library updates.

Starting with 2.1.0, Ruby's versioning policy is more like semantic versioning.[40] Although similar, Ruby's versioning policy is not compatible with semantic versioning:

Ruby	Semantic versioning
MAJOR: Increased when incompatible change which can't be released in MINOR. Reserved for special events.	MAJOR: Increased when you make incompatible API changes.
MINOR: increased every Christmas, may be API incompatible.	MINOR: increased when you add functionality in a backwards-compatible manner.
TEENY: security or bug fix which maintains API compatibility. May be increased more than 10 (such as 2.1.11), and will be released every 2–3 months.	PATCH: increased when you make backwards-compatible bug fixes.
PATCH: number of commits since last MINOR release (will be reset at 0 when releasing MINOR).	-
Semantic versioning also provides additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format, not available at Ruby.

Ruby 2.1 has been obsolete since April 1, 2017,[41] and it will no longer receive bug and security fixes. Users are advised to upgrade to a more recent version.

Ruby 2.2
Ruby 2.2.0 was released on Christmas Day in 2014.[42] The release includes speed-ups, bugfixes, and library updates and removes some deprecated APIs. Most notably, Ruby 2.2.0 introduces changes to memory handling – an incremental garbage collector, support for garbage collection of symbols and the option to compile directly against jemalloc. It also contains experimental support for using vfork(2) with system() and spawn(), and added support for the Unicode 7.0 specification.

Features that were made obsolete or removed include callcc, the DL library, Digest::HMAC, lib/rational.rb, lib/complex.rb, GServer, Logger::Application as well as various C API functions.[43]

Ruby 2.2 has been obsolete since April 1, 2018,[44] and it will no longer receive bug and security fixes. Users are advised to upgrade to a more recent version.

PowerPC64 performance
Since version 2.2.1,[45] Ruby MRI performance on PowerPC64 was improved.[46][47][48]
Ruby 2.3
Ruby 2.3.0 was released on Christmas Day in 2015. A few notable changes include:

The ability to mark all string literals as frozen by default with a consequently large performance increase in string operations.[49]
Hash comparison to allow direct checking of key/value pairs instead of just keys.
A new safe navigation operator &. that can ease nil handling (e.g. instead of if obj && obj.foo && obj.foo.bar, we can use if obj&.foo&.bar).
The did_you_mean gem is now bundled by default and required on startup to automatically suggest similar name matches on a NameError or NoMethodError.
Hash#dig and Array#dig to easily extract deeply nested values (e.g. given profile = { social: { wikipedia: { name: 'Foo Baz' } } }, the value Foo Baz can now be retrieved by profile.dig(:social, :wikipedia, :name)).
.grep_v(regexp) which will match all negative examples of a given regular expression in addition to other new features.
The 2.3 branch also includes many performance improvements, updates, and bugfixes including changes to Proc#call, Socket and IO use of exception keywords, Thread#name handling, default passive Net::FTP connections, and Rake being removed from stdlib.[50]

Ruby 2.4
Ruby 2.4.0 was released on Christmas Day in 2016. A few notable changes include:

Binding#irb: Start a REPL session similar to binding.pry
Unify Fixnum and Bignum into Integer class
String supports Unicode case mappings, not just ASCII
A new method, Regexp#match?, which is a faster boolean version of Regexp#match
Thread deadlock detection now shows threads with their backtrace and dependency
The 2.4 branch also includes performance improvements to hash table, Array#max, Array#min, and instance variable access.[51]

Ruby 2.5
Ruby 2.5.0 was released on Christmas Day in 2017.[52] A few notable changes include:

rescue and ensure statements automatically use a surrounding do-end block (less need for extra begin-end blocks)
Method-chaining with yield_self
Support branch coverage and method coverage measurement
Easier Hash transformations with Hash#slice and Hash#transform_keys
On top of that come a lot of performance improvements like faster block passing (3 times faster), faster Mutexes, faster ERB templates and improvements on some concatenation methods.

Ruby 2.6
Ruby 2.6.0 was released on Christmas Day in 2018.[53] A few notable changes include:

JIT (experimental)
RubyVM::AbstractSyntaxTree (experimental)
Ruby 2.7
Ruby 2.7.0 was released on Christmas Day in 2019.[54] A few notable changes include:

Pattern Matching (experimental)
REPL improvement
Compaction GC
Separation of positional and keyword arguments
Table of versions
Version	Latest teeny version	Initial release date	End of support phase	End of security maintenance phase
1.0	NA	1996-12-25[55]	NA	NA
1.8	1.8.7-p375[56]	2003-08-04[57]	2012-06[58]	2014-07-01[59]
1.9	1.9.3-p551[60]	2007-12-25[61]	2014-02-23[62]	2015-02-23[63]
2.0	2.0.0-p648[64]	2013-02-24[65]	2015-02-24[64]	2016-02-24[64]
2.1	2.1.10[66]	2013-12-25[67]	2016-03-30[68][69]	2017-03-31[70][71]
2.2	2.2.10[72]	2014-12-25[73]	2017-03-28[74]	2018-03-31[71]
2.3	2.3.8[75]	2015-12-25[76]	2018-06-20[77]	2019-03-31[77]
2.4	2.4.10[78]	2016-12-25[79]	2019-04-01[80]	2020-04-01[80]
2.5	2.5.8[81]	2017-12-25[82]	TBA	TBA
2.6	2.6.6[83]	2018-12-25[84]	TBA	TBA
2.7	2.7.1[85]	2019-12-25[86]	TBA	TBA
3.0		2020[87][88]	TBA	TBA
Legend:Old versionOlder version, still maintainedLatest versionFuture release
Philosophy

Yukihiro Matsumoto, the creator of Ruby
Matsumoto has said that Ruby is designed for programmer productivity and fun, following the principles of good user interface design.[89] At a Google Tech Talk in 2008 Matsumoto further stated, "I hope to see Ruby help every programmer in the world to be productive, and to enjoy programming, and to be happy. That is the primary purpose of Ruby language."[90] He stresses that systems design needs to emphasize human, rather than computer, needs:[91]

Often people, especially computer engineers, focus on the machines. They think, "By doing this, the machine will run fast. By doing this, the machine will run more effectively. By doing this, the machine will something something something." They are focusing on machines. But in fact we need to focus on humans, on how humans care about doing programming or operating the application of the machines. We are the masters. They are the slaves.

Ruby is said to follow the principle of least astonishment (POLA), meaning that the language should behave in such a way as to minimize confusion for experienced users. Matsumoto has said his primary design goal was to make a language that he himself enjoyed using, by minimizing programmer work and possible confusion. He has said that he had not applied the principle of least astonishment to the design of Ruby,[91] but nevertheless the phrase has come to be closely associated with the Ruby programming language. The phrase has itself been a source of surprise, as novice users may take it to mean that Ruby's behaviors try to closely match behaviors familiar from other languages. In a May 2005 discussion on the newsgroup comp.lang.ruby, Matsumoto attempted to distance Ruby from POLA, explaining that because any design choice will be surprising to someone, he uses a personal standard in evaluating surprise. If that personal standard remains consistent, there would be few surprises for those familiar with the standard.[92]

Matsumoto defined it this way in an interview:[91]

Everyone has an individual background. Someone may come from Python, someone else may come from Perl, and they may be surprised by different aspects of the language. Then they come up to me and say, 'I was surprised by this feature of the language, so Ruby violates the principle of least surprise.' Wait. Wait. The principle of least surprise is not for you only. The principle of least surprise means principle of least my surprise. And it means the principle of least surprise after you learn Ruby very well. For example, I was a C++ programmer before I started designing Ruby. I programmed in C++ exclusively for two or three years. And after two years of C++ programming, it still surprises me.

Features
Thoroughly object-oriented with inheritance, mixins and metaclasses[93]
Dynamic typing and duck typing
Everything is an expression (even statements) and everything is executed imperatively (even declarations)
Succinct and flexible syntax[94] that minimizes syntactic noise and serves as a foundation for domain-specific languages[95]
Dynamic reflection and alteration of objects to facilitate metaprogramming[96]
Lexical closures, iterators and generators, with a block syntax[97]
Literal notation for arrays, hashes, regular expressions and symbols
Embedding code in strings (interpolation)
Default arguments
Four levels of variable scope (global, class, instance, and local) denoted by sigils or the lack thereof
Garbage collection
First-class continuations
Strict boolean coercion rules (everything is true except false and nil)
Exception handling
Operator overloading
Built-in support for rational numbers, complex numbers and arbitrary-precision arithmetic
Custom dispatch behavior (through method_missing and const_missing)
Native threads and cooperative fibers (fibers are a 1.9/YARV feature)
Support for Unicode and multiple character encodings.
Native plug-in API in C
Interactive Ruby Shell (a REPL)
Centralized package management through RubyGems
Implemented on all major platforms
Large standard library, including modules for YAML, JSON, XML, CGI, OpenSSL, HTTP, FTP, RSS, curses, zlib and Tk[98]
Semantics
Ruby is object-oriented: every value is an object, including classes and instances of types that many other languages designate as primitives (such as integers, booleans, and "null"). Variables always hold references to objects. Every function is a method and methods are always called on an object. Methods defined at the top level scope become methods of the Object class. Since this class is an ancestor of every other class, such methods can be called on any object. They are also visible in all scopes, effectively serving as "global" procedures. Ruby supports inheritance with dynamic dispatch, mixins and singleton methods (belonging to, and defined for, a single instance rather than being defined on the class). Though Ruby does not support multiple inheritance, classes can import modules as mixins.

Ruby has been described as a multi-paradigm programming language: it allows procedural programming (defining functions/variables outside classes makes them part of the root, 'self' Object), with object orientation (everything is an object) or functional programming (it has anonymous functions, closures, and continuations; statements all have values, and functions return the last evaluation). It has support for introspection, reflection and metaprogramming, as well as support for interpreter-based[99] threads. Ruby features dynamic typing, and supports parametric polymorphism.

According to the Ruby FAQ, the syntax is similar to Perl and the semantics are similar to Smalltalk, but it differs greatly from Python.[100]

Syntax
The syntax of Ruby is broadly similar to that of Perl and Python. Class and method definitions are signaled by keywords, whereas code blocks can be both be defined by keywords or braces. In contrast to Perl, variables are not obligatorily prefixed with a sigil. When used, the sigil changes the semantics of scope of the variable. For practical purposes there is no distinction between expressions and statements.[101][102] Line breaks are significant and taken as the end of a statement; a semicolon may be equivalently used. Unlike Python, indentation is not significant.

One of the differences from Python and Perl is that Ruby keeps all of its instance variables completely private to the class and only exposes them through accessor methods (attr_writer, attr_reader, etc.). Unlike the "getter" and "setter" methods of other languages like C++ or Java, accessor methods in Ruby can be created with a single line of code via metaprogramming; however, accessor methods can also be created in the traditional fashion of C++ and Java. As invocation of these methods does not require the use of parentheses, it is trivial to change an instance variable into a full function, without modifying a single line of calling code or having to do any refactoring achieving similar functionality to C# and VB.NET property members.

Python's property descriptors are similar, but come with a trade-off in the development process. If one begins in Python by using a publicly exposed instance variable, and later changes the implementation to use a private instance variable exposed through a property descriptor, code internal to the class may need to be adjusted to use the private variable rather than the public property. Ruby's design forces all instance variables to be private, but also provides a simple way to declare set and get methods. This is in keeping with the idea that in Ruby, one never directly accesses the internal members of a class from outside the class; rather, one passes a message to the class and receives a response.