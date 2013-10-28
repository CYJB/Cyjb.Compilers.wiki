# StateData.Transitions 属性 #

获取 DFA 状态的转移。

**命名空间：** [Cyjb.Compiler.Lexer](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public IList<int> Transitions { get; }

**属性值**

类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)>  
其长度与词法分析器使用的字符类数量 [CharClassCount](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule`1.CharClassCount) 相同。使用 ``-1`` 表示空转移。

## 请参见 ##

**参考**

 - [StateData 结构](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.StateData)
 - [Cyjb.Compiler.Lexer 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
