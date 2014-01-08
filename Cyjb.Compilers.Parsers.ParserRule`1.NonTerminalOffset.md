# ParserRule&lt;T&gt;.NonTerminalOffset 属性 #

获取非终结符的索引偏移量。

**命名空间：** [Cyjb.Compilers.Parsers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public int NonTerminalOffset { get; }

**属性值**

类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
非终结符的索引偏移量，大于等于该值的标识符，对应的都是非终结符；大于等于零，小于该值的标识符，都认为是终结符。

## 请参见 ##

**参考**

 - [ParserRule&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.ParserRule`1)
 - [Cyjb.Compilers.Parsers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
