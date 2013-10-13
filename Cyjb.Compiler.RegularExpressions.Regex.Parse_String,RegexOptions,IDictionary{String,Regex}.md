# Regex.Parse 方法 (string, RegexOptions, IDictionary&lt;string, Regex&gt;) #

根据给定的字符串解析正则表达式。

**命名空间：** [Cyjb.Compiler.RegularExpressions](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public static Regex Parse (
		string pattern,
		RegexOptions option,
		IDictionary<string, Regex> regexDef
	)


**参数**

*pattern*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;正则表达式的模式字符串。

*option*  
&nbsp;&nbsp;类型：[Cyjb.Compiler.RegularExpressions.RegexOptions](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexOptions)  
&nbsp;&nbsp;正则表达式的选项。

*regexDef*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IDictionary](http://msdn2.microsoft.com/zh-CN/library/s4ys34ea)<[String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf), [Regex](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.Regex)>  
&nbsp;&nbsp;正则表达式的定义。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Compiler.RegularExpressions.Regex](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.Regex)  
&nbsp;&nbsp;解析得到的正则表达式。

## 请参见 ##

**参考**

 - [Parse 重载](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.Regex.Parse)
 - [Regex 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.Regex)
 - [Cyjb.Compiler.RegularExpressions 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
