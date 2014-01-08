# StateData.Actions 属性 #

获取 LR 语法分析表的动作。

**命名空间：** [Cyjb.Compilers.Parsers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public IList<ParseAction> Actions { get; }

**属性值**

类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[ParseAction](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.ParseAction)>  
LR 语法分析表的动作，每个元素分别对应唯一归约、分析错误、文件结束和所有终结符。其长度与 [ActionCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.ParserRule`1.ActionCount) 相同，索引 ``0`` 表示唯一归约，索引 ``1`` 表示分析错误，索引 ``2`` 表示文件结束，剩余的对应所有终结符。

## 请参见 ##

**参考**

 - [StateData 结构](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData)
 - [Cyjb.Compilers.Parsers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
