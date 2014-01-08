# Regex.Parse 方法 (SourceReader, RegexOptions, IDictionary&lt;string, Regex&gt;) #

根据给定的源文件读取器解析正则表达式。

**命名空间：** [Cyjb.Compilers.RegularExpressions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public static Regex Parse (
		SourceReader reader,
		RegexOptions option,
		IDictionary<string, Regex> regexDef
	)


**参数**

*reader*  
&nbsp;&nbsp;类型：[Cyjb.IO.SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)  
&nbsp;&nbsp;正则表达式的源文件读取器。

*option*  
&nbsp;&nbsp;类型：[Cyjb.Compilers.RegularExpressions.RegexOptions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.RegexOptions)  
&nbsp;&nbsp;正则表达式的选项。

*regexDef*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IDictionary](http://msdn2.microsoft.com/zh-CN/library/s4ys34ea)<[String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf), [Regex](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)>  
&nbsp;&nbsp;正则表达式的定义。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Compilers.RegularExpressions.Regex](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)  
&nbsp;&nbsp;解析得到的正则表达式。

## 请参见 ##

**参考**

 - [Parse 重载](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex.Parse)
 - [Regex 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)
 - [Cyjb.Compilers.RegularExpressions 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
