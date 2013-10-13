# LexerRule.SymbolIndex 属性 #

获取 DFA 状态对应的终结符索引。

**命名空间：** [Cyjb.Compiler.Lexer](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public IList<IList<int>> SymbolIndex { get; }

**属性值**

类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)>>  
DFA 状态对应的终结符索引，其长度与 DFA 的状态数相同，即为 [Count](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule.Count)。使用大于零，小于终结符数量 [SymbolCount](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule.SymbolCount) 的数表示终结符索引，使用 [MaxValue](http://msdn2.microsoft.com/zh-CN/library/92chhbf3) - index 表示向前看符号的头节点。

## 请参见 ##

**参考**

 - [LexerRule 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule)
 - [Cyjb.Compiler.Lexer 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
