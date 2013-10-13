# LexerRule.Trailing 属性 #

获取向前看符号的信息。

**命名空间：** [Cyjb.Compiler.Lexer](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public IList<Nullable<int>> Trailing { get; }

**属性值**

类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[Nullable](http://msdn2.microsoft.com/zh-CN/library/b3h38hb0)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)>>  
终结符的向前看信息，其长度与定义的终结符的数量相同。其中 ``null`` 表示不是向前看符号，正数表示前面长度固定，负数表示后面长度固定，``0`` 表示长度不固定。。

## 请参见 ##

**参考**

 - [LexerRule 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule)
 - [Cyjb.Compiler.Lexer 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
