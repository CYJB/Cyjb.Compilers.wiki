# Grammar&lt;T&gt;.DefineSymbol 方法 (T, Regex, Action&lt;ReaderController&lt;T&gt;&gt;) #

定义具有指定正则表达式和动作的终结符。

**命名空间：** [Cyjb.Compiler](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public void DefineSymbol (
		T id,
		Regex regex,
		Action<ReaderController<T>> action
	)


**参数**

*id*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar`1)  
&nbsp;&nbsp;终结符的标识符，不能与 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类中定义的特殊标识符相同。

*regex*  
&nbsp;&nbsp;类型：[Cyjb.Compiler.RegularExpressions.Regex](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.Regex)  
&nbsp;&nbsp;终结符对应的正则表达式。

*action*  
&nbsp;&nbsp;类型：[System.Action](http://msdn2.microsoft.com/zh-CN/library/018hxwa8)<[ReaderController](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.ReaderController`1)<[T](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar`1)>>  
&nbsp;&nbsp;终结符的动作。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
标识符与 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类中定义的特殊标识符相同。

## 请参见 ##

**参考**

 - [DefineSymbol 重载](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar`1.DefineSymbol)
 - [Grammar&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar`1)
 - [Cyjb.Compiler 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
