这是我开发的 C# 编译类库，以 BSD 协议发布。基于 .Net Framework 4.0，使用 Visual Studio 2012 作为开发工具。

本项目包括一些与编译相关的类，目前包括词法分析器和 LALR 语法分析器。

关于详细的实现和原理，请访问我的[博客](http://www.cnblogs.com/cyjb/)。

C# 词法分析器系列博文

 - [C# 词法分析器（一）词法分析介绍](http://www.cnblogs.com/cyjb/archive/p/LexerIntroduce.html)
 - [C# 词法分析器（二）输入缓冲和代码定位](http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html)
 - [C# 词法分析器（三）正则表达式](http://www.cnblogs.com/cyjb/archive/p/LexerRegex.html)
 - [C# 词法分析器（四）构造 NFA](http://www.cnblogs.com/cyjb/archive/p/LexerNfa.html)
 - [C# 词法分析器（五）转换 DFA](http://www.cnblogs.com/cyjb/archive/p/LexerDfa.html)
 - [C# 词法分析器（六）构造词法分析器](http://www.cnblogs.com/cyjb/archive/p/LexerLexer.html)

# 命名空间 #

[Cyjb.Compilers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)
&nbsp;
Cyjb.Compilers 命名空间包含与语法规则定义，以及获取词法分析器、语法分析器相关的类。

[Cyjb.Compilers.Lexers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)
&nbsp;
Cyjb.Compilers.Lexers 命名空间包含与编译原理中词法分析相关的类，可以用于构造词法分析器。

[Cyjb.Compilers.Parsers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)
&nbsp;
Cyjb.Compilers.Parsers 命名空间包含与编译原理中语法分析相关的类，可以用于构造语法分析器。

[Cyjb.Compilers.RegularExpressions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)
&nbsp;
Cyjb.Compilers.RegularExpressions 命名空间包含与编译原理中正则表达式相关的类，可以用于表示词法。

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
