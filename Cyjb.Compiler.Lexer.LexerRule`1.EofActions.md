# LexerRule&lt;T&gt;.EofActions 属性 #

获取 EOF 动作。

**命名空间：** [Cyjb.Compiler.Lexer](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public IList<Action<ReaderController<T>>> EofActions { get; }

**属性值**

类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[Action](http://msdn2.microsoft.com/zh-CN/library/018hxwa8)<[ReaderController](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.ReaderController`1)<[T](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule`1)>>>  
与文件结束对应的动作，其长度与定义的上下文数量 [ContextCount](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule`1.ContextCount) 相同。

## 请参见 ##

**参考**

 - [LexerRule&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule`1)
 - [Cyjb.Compiler.Lexer 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
