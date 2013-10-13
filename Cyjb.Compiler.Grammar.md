# Grammar 类 #

表示词法分析或语法分析中使用的语法规则。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Compiler.Grammar](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar)

**命名空间：** [Cyjb.Compiler](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	[Serializable]
	public sealed class Grammar

**Grammar** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Grammar()](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar..ctor)
&nbsp; 
初始化 [Grammar](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Contexts](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.Contexts)
&nbsp; 
获取词法分析器上下文列表。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[LexerRule](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.LexerRule)
&nbsp; 
获取识别当前语法规则的词法分析器规则。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Regexs](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.Regexs)
&nbsp; 
获取定义的正则表达式的字典。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[TerminalSymbols](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.TerminalSymbols)
&nbsp; 
获取定义的终结符号的集合。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineContext](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineContext)
&nbsp; 
定义一个新的词法分析器的上下文。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineInclusiveContext](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineInclusiveContext)
&nbsp; 
定义一个新的词法分析器的包含型上下文。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineRegex(string, Regex)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineRegex_String,Regex)
&nbsp; 
定义一个指定名称的正则表达式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineRegex(string, string)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineRegex_String,String)
&nbsp; 
定义一个指定名称的正则表达式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(Regex)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_Regex)
&nbsp; 
定义一个使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(Regex, Action&lt;ReaderController&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_Regex,Action{ReaderController})
&nbsp; 
定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(Regex, Action&lt;ReaderController&gt;, IEnumerable&lt;string&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_Regex,Action{ReaderController},IEnumerable{String})
&nbsp; 
在指定上下文中定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(Regex, IEnumerable&lt;string&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_Regex,IEnumerable{String})
&nbsp; 
在指定上下文中定义使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_String)
&nbsp; 
定义使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string, Action&lt;ReaderController&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_String,Action{ReaderController})
&nbsp; 
定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string, Regex)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_String,Regex)
&nbsp; 
定义一个使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string, Regex, Action&lt;ReaderController&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_String,Regex,Action{ReaderController})
&nbsp; 
定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string, Regex, Action&lt;ReaderController&gt;, IEnumerable&lt;string&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_String,Regex,Action{ReaderController},IEnumerable{String})
&nbsp; 
在指定上下文中定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string, Regex, IEnumerable&lt;string&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_String,Regex,IEnumerable{String})
&nbsp; 
在指定上下文中定义使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string, string)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_String,String)
&nbsp; 
定义使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string, string, Action&lt;ReaderController&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.DefineSymbol_String,String,Action{ReaderController})
&nbsp; 
定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetReader(SourceReader)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.GetReader_SourceReader)
&nbsp; 
返回指定源文件的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetReader(string)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.GetReader_String)
&nbsp; 
返回指定源文件的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetRejectableReader(SourceReader)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.GetRejectableReader_SourceReader)
&nbsp; 
返回指定源文件的允许拒绝的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetRejectableReader(string)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.GetRejectableReader_String)
&nbsp; 
返回指定源文件的允许拒绝的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 字段 ##

![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[InitialContext](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Grammar.InitialContext)
&nbsp; 
初始的词法分析器上下文。


## 请参见 ##

**参考**

 - [Cyjb.Compiler 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
