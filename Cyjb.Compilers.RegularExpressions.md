# Cyjb.Compilers.RegularExpressions 命名空间 #

Cyjb.Compilers.RegularExpressions 命名空间包含与编译原理中正则表达式相关的类，可以用于表示词法。

## 类 ##

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[AlternationExp](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.AlternationExp)
&nbsp;
表示并联的正则表达式。

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[AnchorExp](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.AnchorExp)
&nbsp;
表示定位点的正则表达式。

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[CharClassExp](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.CharClassExp)
&nbsp;
表示字符类的正则表达式。

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[ConcatenationExp](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.ConcatenationExp)
&nbsp;
表示连接的正则表达式。

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[EndOfFileExp](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.EndOfFileExp)
&nbsp;
表示文件结尾的正则表达式。

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[LiteralExp](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.LiteralExp)
&nbsp;
表示逐字字符串的正则表达式。

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[Regex](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)
&nbsp;
表示正则表达式。

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[RegexCharClass](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.RegexCharClass)
&nbsp;
表示正则表达式的字符类。

![公共类](http://i.msdn.microsoft.com/dynimg/IC29808.gif)
&nbsp;
[RepeatExp](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.RepeatExp)
&nbsp;
表示重复多次的正则表达式。

## 枚举 ##

![公共枚举](http://i.msdn.microsoft.com/dynimg/IC134134.gif)
&nbsp;
[RegexOptions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.RegexOptions)
&nbsp;
提供用于设置正则表达式选项的枚举值。

## 备注 ##

这里的正则表达式，与 [.NET Framework 正则表达式](http://msdn.microsoft.com/ZH-CN/library/vstudio/hs600312(v=vs.110).aspx)不同，它是专门用于定义词法的。更多信息请参考我的系列博文 [《C# 词法分析器（三）正则表达式》](http://www.cnblogs.com/cyjb/archive/p/LexerRegex.html)。

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
