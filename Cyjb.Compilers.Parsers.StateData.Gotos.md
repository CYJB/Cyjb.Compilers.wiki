# StateData.Gotos 属性 #

获取 LR 语法分析表的转移。

**命名空间：** [Cyjb.Compilers.Parsers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public IList<int> Gotos { get; }

**属性值**

类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)>  
LR 语法分析表的转移，每个元素分别对应所有非终结符。其中大于等于零的数表示转移到的状态，``-1`` 表示不存在转移。

## 请参见 ##

**参考**

 - [StateData 结构](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData)
 - [Cyjb.Compilers.Parsers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
