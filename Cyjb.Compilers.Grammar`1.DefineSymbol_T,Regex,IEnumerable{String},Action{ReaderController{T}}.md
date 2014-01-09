# Grammar&lt;T&gt;.DefineSymbol 方法 (T, Regex, IEnumerable&lt;string&gt;, Action&lt;ReaderController&lt;T&gt;&gt;) #

在指定上下文中定义具有指定正则表达式和动作的终结符。

**命名空间：** [Cyjb.Compilers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public void DefineSymbol (
		T id,
		Regex regex,
		IEnumerable<string> contexts,
		Action<ReaderController<T>> action
	)


**参数**

*id*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1)  
&nbsp;&nbsp;终结符的标识符，不能与 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类中定义的特殊标识符相同。

*regex*  
&nbsp;&nbsp;类型：[Cyjb.Compilers.RegularExpressions.Regex](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)  
&nbsp;&nbsp;终结符对应的正则表达式。

*contexts*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)>  
&nbsp;&nbsp;定义终结符的上下文。

*action*  
&nbsp;&nbsp;类型：[System.Action](http://msdn2.microsoft.com/zh-CN/library/018hxwa8)<[ReaderController](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1)<[T](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1)>>  
&nbsp;&nbsp;终结符的动作。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
标识符与 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类中定义的特殊标识符相同。

## 请参见 ##

**参考**

 - [DefineSymbol 重载](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol)
 - [Grammar&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1)
 - [Cyjb.Compilers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
