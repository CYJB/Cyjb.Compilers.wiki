# ProductionBody&lt;T&gt;.Action 方法 #

设置当前产生式体的动作。

**命名空间：** [Cyjb.Compiler](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public ProductionBody<T> Action (
		Func<ParserController<T>, object> prodAction
	)


**参数**

*prodAction*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[ParserController](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.ParserController`1)<[T](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.ProductionBody`1)>, [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)>  
&nbsp;&nbsp;当前产生式体的动作。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Compiler.ProductionBody](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.ProductionBody`1)<[T](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.ProductionBody`1)>  
&nbsp;&nbsp;当前产生式体。

## 请参见 ##

**参考**

 - [ProductionBody&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.ProductionBody`1)
 - [Cyjb.Compiler 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
