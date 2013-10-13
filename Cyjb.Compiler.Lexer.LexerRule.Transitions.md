# LexerRule.Transitions 方法 #

返回 DFA 中指定状态在指定字符类上的转移。

**命名空间：** [Cyjb.Compiler.Lexer](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public int Transitions (
		int state,
		int cc
	)


**参数**

*state*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;当前状态。

*cc*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;当前字符类。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;目标状态。

## 请参见 ##

**参考**

 - [LexerRule 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule)
 - [Cyjb.Compiler.Lexer 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
