# Grammar.DefineSymbol 方法 (string, Regex, Action&lt;ReaderController&gt;, IEnumerable&lt;string&gt;) #

在指定上下文中定义具有指定正则表达式和动作的终结符。

**命名空间：** [Cyjb.Compiler](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public void DefineSymbol (
		string id,
		Regex regex,
		Action<ReaderController> action,
		IEnumerable<string> contexts
	)


**参数**

*id*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;终结符的标识符。

*regex*  
&nbsp;&nbsp;类型：[Cyjb.Compiler.RegularExpressions.Regex](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.Regex)  
&nbsp;&nbsp;终结符对应的正则表达式。

*action*  
&nbsp;&nbsp;类型：[System.Action](http://msdn2.microsoft.com/zh-CN/library/018hxwa8)<[ReaderController](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.ReaderController)>  
&nbsp;&nbsp;终结符的动作。

*contexts*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)>  
&nbsp;&nbsp;定义终结符的上下文。

## 请参见 ##

**参考**

 - [DefineSymbol 重载](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol)
 - [Grammar 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar)
 - [Cyjb.Compiler 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
