# RegexOptions 枚举 #

提供用于设置正则表达式选项的枚举值。

**命名空间：** [Cyjb.Compilers.RegularExpressions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	[Flags]
	public enum RegexOptions

## 成员 ##

 - None
&nbsp;
指定不设置选项。
 - IgnoreCase
&nbsp;
指定不区分大小写的匹配。
 - Singleline
&nbsp;
指定单行模式。更改点 (.) 的含义，使它与每一个字符匹配（而不是与除 \n 之外的每个字符匹配）。
 - IgnorePatternWhiteSpace
&nbsp;
消除模式中的非转义空白并启用由 # 标记的注释。但是，[IgnorePatternWhiteSpace](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.RegexOptions.IgnorePatternWhiteSpace) 值不会影响或消除字符类中的空白。
 - EcmaScript
&nbsp;
为表达式启用符合 ECMAScript 的行为。该值只能与 IgnoreCase 值一起使用。该值与其他任何值一起使用均将导致异常。
 - CultureInvariant
&nbsp;
指定忽略语言中的区域性差异。
 - EndPatternByWhiteSpace
&nbsp;
遇到非转义空白则结束模式。但是，[EndPatternByWhiteSpace](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.RegexOptions.EndPatternByWhiteSpace) 值不会影响字符类和括号中的空白。

## 请参见 ##

**参考**

 - [Cyjb.Compilers.RegularExpressions 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
