# LexerRule&lt;T&gt;.ContainsBeginningOfLineHeader 属性 #

获取当前词法分析器中，是否包含与行首匹配对应的头节点。

**命名空间：** [Cyjb.Compilers.Lexers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public bool ContainsBeginningOfLineHeader { get; set; }

**属性值**

类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
如果包含与行首匹配对应的头节点，则为 ``true``，包含 [ContextCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.ContextCount) * 2 个头节点；否则为 ``false``，只包含 [ContextCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.ContextCount) 个头节点。

## 请参见 ##

**参考**

 - [LexerRule&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1)
 - [Cyjb.Compilers.Lexers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
