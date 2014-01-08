# ProductionData&lt;T&gt; 构造函数 (int, int, Func&lt;ParserController&lt;T&gt;, object&gt;) #

使用产生式的数据初始化 [ProductionData&lt;T&gt;](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.ProductionData`1) 结构的新实例。

**命名空间：** [Cyjb.Compilers.Parsers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public ProductionData<T> (
		int head,
		int bodySize,
		Func<ParserController<T>, object> action
	)


**参数**

*head*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;产生式头的索引。

*bodySize*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;产生式体包含的符号个数。

*action*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[ParserController](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ParserController`1)<[T](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.ProductionData`1)>, [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)>  
&nbsp;&nbsp;产生式对应的动作。

## 请参见 ##

**参考**

 - [ProductionData&lt;T&gt; 结构](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.ProductionData`1)
 - [Cyjb.Compilers.Parsers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
