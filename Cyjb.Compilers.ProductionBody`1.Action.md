# ProductionBody&lt;T&gt;.Action 方法 #

设置当前产生式体的动作。

**命名空间：** [Cyjb.Compilers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public ProductionBody<T> Action (
		Func<ParserController<T>, object> prodAction
	)


**参数**

*prodAction*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[ParserController](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ParserController`1)<[T](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ProductionBody`1)>, [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)>  
&nbsp;&nbsp;当前产生式体的动作。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Compilers.ProductionBody](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ProductionBody`1)<[T](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ProductionBody`1)>  
&nbsp;&nbsp;当前产生式体。

## 请参见 ##

**参考**

 - [ProductionBody&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ProductionBody`1)
 - [Cyjb.Compilers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
