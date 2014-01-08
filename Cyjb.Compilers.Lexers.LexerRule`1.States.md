# LexerRule&lt;T&gt;.States 属性 #

获取词法分析器的 DFA 状态列表。

**命名空间：** [Cyjb.Compilers.Lexers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public IList<StateData> States { get; }

**属性值**

类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[StateData](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.StateData)>  
词法分析器的 DFA 状态列表，其长度与词法分析器中定义的 DFA 状态数量 [StateCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.StateCount) 相同。

## 请参见 ##

**参考**

 - [LexerRule&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1)
 - [Cyjb.Compilers.Lexers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
