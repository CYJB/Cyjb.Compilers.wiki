# ParserRule&lt;T&gt;.NonTerminalOffset 属性 #

获取非终结符的索引偏移量。

**命名空间：** [Cyjb.Compiler.Parser](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public int NonTerminalOffset { get; }

**属性值**

类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
非终结符的索引偏移量，大于等于该值的标识符，对应的都是非终结符；大于等于零，小于该值的标识符，都认为是终结符。

## 请参见 ##

**参考**

 - [ParserRule&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1)
 - [Cyjb.Compiler.Parser 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
