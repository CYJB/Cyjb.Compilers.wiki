# ParserConflict 构造函数 (int, string, int, ParserConflictItem[]) #

使用冲突的信息初始化 [ParserConflict](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserConflict) 类的新实例。

**命名空间：** [Cyjb.Compiler.Parser](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public ParserConflict (
		int state,
		string symbol,
		int choice,
		ParserConflictItem[] items
	)


**参数**

*state*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;产生冲突的状态。

*symbol*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;产生冲突的终结符。

*choice*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;被选择的冲突项。

*items*  
&nbsp;&nbsp;类型：[Cyjb.Compiler.Parser.ParserConflictItem](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserConflictItem)[]  
&nbsp;&nbsp;冲突项。

## 请参见 ##

**参考**

 - [ParserConflict 类](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserConflict)
 - [Cyjb.Compiler.Parser 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
