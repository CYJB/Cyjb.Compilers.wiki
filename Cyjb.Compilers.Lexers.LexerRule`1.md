# LexerRule&lt;T&gt; 类 #

表示词法分析器的规则。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Compilers.Lexers.LexerRule](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1)<[T](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1)>

**命名空间：** [Cyjb.Compilers.Lexers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	[Serializable]
	public sealed class LexerRule<T>

**类型参数**

T : 词法单元标识符的类型，必须是一个枚举类型。

**LexerRule&lt;T&gt;** 类公开以下成员。

## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CharClass](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.CharClass)
&nbsp; 
获取字符类的数据。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CharClassCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.CharClassCount)
&nbsp; 
获取词法分析器使用的字符类数量。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ContainsBeginningOfLineHeader](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.ContainsBeginningOfLineHeader)
&nbsp; 
获取当前词法分析器中，是否包含与行首匹配对应的头节点。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ContextCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.ContextCount)
&nbsp; 
获取词法分析器中定义的上下文数量。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Contexts](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.Contexts)
&nbsp; 
获取词法分析的上下文字典。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[EofActions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.EofActions)
&nbsp; 
获取 EOF 动作。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[StateCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.StateCount)
&nbsp; 
获取词法分析器的 DFA 状态数量。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[States](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.States)
&nbsp; 
获取词法分析器的 DFA 状态列表。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[SymbolCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.SymbolCount)
&nbsp; 
获取词法分析器中定义的终结符数量。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Symbols](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.Symbols)
&nbsp; 
获取词法分析器的终结符列表。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[TrailingType](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.TrailingType)
&nbsp; 
获取向前看符号的类型。


## 方法 ##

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
允许对象在“垃圾回收”回收之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetReader(SourceReader)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.GetReader_SourceReader)
&nbsp; 
返回指定源文件的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetReader(string)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.GetReader_String)
&nbsp; 
返回指定源文件的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetRejectableReader(SourceReader)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.GetRejectableReader_SourceReader)
&nbsp; 
返回指定源文件的允许拒绝的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetRejectableReader(string)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.GetRejectableReader_String)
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
[RemoveBeginningOfLineHeader](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.RemoveBeginningOfLineHeader)
&nbsp; 
移除行首匹配的头节点，该操作会将头节点的数量减半，并调整状态索引。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SortStates](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.SortStates)
&nbsp; 
对状态进行排序。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 备注 ##


[LexerRule&lt;T&gt;](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1) 类包含了用于构造词法分析器的全部信息，一般用于自己构造词法分析器。如果不希望手动构造词法分析器，请使用 [GetReader(SourceReader)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.GetReader_SourceReader) 或 [GetRejectableReader(SourceReader)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.GetRejectableReader_SourceReader) 方法，得到自动构造的词法分析器。

关于如何构造自己的词法分析器，可以参考我的博文[《C# 词法分析器（六）构造词法分析器》](http://www.cnblogs.com/cyjb/archive/p/LexerLexer.html)。


## 请参见 ##

**参考**

 - [Grammar&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1)
 - [Cyjb.Compilers.Lexers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)

**其它资源**

 - [《C# 词法分析器（六）构造词法分析器》](http://www.cnblogs.com/cyjb/archive/p/LexerLexer.html)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
