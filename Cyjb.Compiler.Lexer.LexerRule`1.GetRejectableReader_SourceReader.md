# LexerRule&lt;T&gt;.GetRejectableReader 方法 (SourceReader) #

返回指定源文件的允许拒绝的词法单元读取器。

**命名空间：** [Cyjb.Compiler.Lexer](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public TokenReader<T> GetRejectableReader (
		SourceReader source
	)


**参数**

*source*  
&nbsp;&nbsp;类型：[Cyjb.IO.SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)  
&nbsp;&nbsp;要读取的源文件。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Text.TokenReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenReader`1)<[T](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule`1)>  
&nbsp;&nbsp;指定源文件的词法单元读取器。

## 请参见 ##

**参考**

 - [GetRejectableReader 重载](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule`1.GetRejectableReader)
 - [LexerRule&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerRule`1)
 - [Cyjb.Compiler.Lexer 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
