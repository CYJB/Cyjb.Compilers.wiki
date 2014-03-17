# Grammar&lt;T&gt; 类 #

表示词法分析或语法分析中使用的语法规则。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Compilers.Grammar](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1)<[T](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1)>

**命名空间：** [Cyjb.Compilers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public sealed class Grammar<T>

**类型参数**

T : 词法单元标识符的类型，必须是一个枚举类型。

**Grammar&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Grammar&lt;T&gt;()](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1..ctor)
&nbsp; 
初始化 [Grammar&lt;T&gt;](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Contexts](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.Contexts)
&nbsp; 
获取词法分析器上下文列表。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[LexerRule](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.LexerRule)
&nbsp; 
获取识别当前语法规则的词法分析器规则。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ParserRule](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.ParserRule)
&nbsp; 
获取识别当前语法规则的语法分析器规则。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Regexs](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.Regexs)
&nbsp; 
获取定义的正则表达式列表。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Body](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.Body)
&nbsp; 
返回产生式体。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CheckSymbolId](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.CheckSymbolId)
&nbsp; 
检查指定符号的标识符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineAssociativity](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineAssociativity)
&nbsp; 
定义具有指定结合性的终结符集合。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineContext](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineContext)
&nbsp; 
定义一个新的词法分析器的上下文。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineInclusiveContext](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineInclusiveContext)
&nbsp; 
定义一个新的词法分析器的包含型上下文。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineRegex(string, Regex)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineRegex_String,Regex)
&nbsp; 
定义一个指定名称的正则表达式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineRegex(string, string)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineRegex_String,String)
&nbsp; 
定义一个指定名称的正则表达式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(T, Regex)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_T,Regex)
&nbsp; 
定义一个使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(T, Regex, Action&lt;ReaderController&lt;T&gt;&gt;)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_T,Regex,Action{ReaderController{T}})
&nbsp; 
定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(T, Regex, IEnumerable&lt;string&gt;)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_T,Regex,IEnumerable{String})
&nbsp; 
在指定上下文中定义使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(T, Regex, IEnumerable&lt;string&gt;, Action&lt;ReaderController&lt;T&gt;&gt;)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_T,Regex,IEnumerable{String},Action{ReaderController{T}})
&nbsp; 
在指定上下文中定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(T, string)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_T,String)
&nbsp; 
定义使用默认接受动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(T, string, Action&lt;ReaderController&lt;T&gt;&gt;)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_T,String,Action{ReaderController{T}})
&nbsp; 
定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(T, ProductionBody&lt;T&gt;[])](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_T,ProductionBody{T}[])
&nbsp; 
定义指定标识符的非终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(Regex, Action&lt;ReaderController&lt;T&gt;&gt;)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_Regex,Action{ReaderController{T}})
&nbsp; 
定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(Regex, IEnumerable&lt;string&gt;, Action&lt;ReaderController&lt;T&gt;&gt;)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_Regex,IEnumerable{String},Action{ReaderController{T}})
&nbsp; 
在指定上下文中定义具有指定正则表达式和动作的终结符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DefineSymbol(string, Action&lt;ReaderController&lt;T&gt;&gt;)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.DefineSymbol_String,Action{ReaderController{T}})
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
[GetParser](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.GetParser)
&nbsp; 
返回词法单元分析器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetReader(SourceReader)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.GetReader_SourceReader)
&nbsp; 
返回指定源文件的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetReader(string)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.GetReader_String)
&nbsp; 
返回指定源文件的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetRejectableReader(SourceReader)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.GetRejectableReader_SourceReader)
&nbsp; 
返回指定源文件的允许拒绝的词法单元读取器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetRejectableReader(string)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Grammar`1.GetRejectableReader_String)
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
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 备注 ##


泛型参数 *T* 必须是一个枚举类型，用于标识词法单元。其中包含了所有终结符和非终结符的定义，要求终结符必须先于非终结符定义，而且它们的值必须是从零开始的。

对于词法分析中的冲突，总是选择最长的词素。如果最长的词素可以与多个模式匹配，则选择最先被定义的模式。关于词法分析的相关信息，请参考我的系列博文[《C# 词法分析器（一）词法分析介绍》](http://www.cnblogs.com/cyjb/archive/p/LexerIntroduce.html)，词法分析器的使用指南请参见[《C# 词法分析器（七）总结》](http://www.cnblogs.com/cyjb/archive/p/LexerSummary.html)。


## 示例 ##

下面简单的构造一个数学算式的词法分析器：

	enum Calc { Id, Add, Sub, Mul, Div, Pow, LBrace, RBrace }
	Grammar<Calc> grammar = new Grammar<Calc>();
	// 终结符的定义。
	grammar.DefineSymbol(Calc.Id, "[0-9]+", c => c.Accept(double.Parse(c.Text)));
	grammar.DefineSymbol(Calc.Add, "\\+");
	grammar.DefineSymbol(Calc.Sub, "\\-");
	grammar.DefineSymbol(Calc.Mul, "\\*");
	grammar.DefineSymbol(Calc.Div, "\\/");
	grammar.DefineSymbol(Calc.Pow, "\\^");
	grammar.DefineSymbol(Calc.LBrace, "\\(");
	grammar.DefineSymbol(Calc.RBrace, "\\)");
	// 吃掉所有空白。
	grammar.DefineSymbol("\\s", c => { });
	// 要分析的源文件。
	string source = "1 + 20 * 3 / 4*(5+6)";
	// 构造词法分析器。
	TokenReader<Calc> reader = grammar.GetReader(source);
	foreach (Token<Calc> token in reader)
	{
		Console.WriteLine(token);
	}

下面构造一个相应的语法分析器：

	enum Calc { Id, Add, Sub, Mul, Div, Pow, LBrace, RBrace, E }
	// 非终结符的定义。
	grammar.DefineSymbol(Calc.E,
		grammar.Body(Calc.Id).Action(c => c[0].Value),
		grammar.Body(Calc.E, Calc.Add, Calc.E).Action(c => (double)c[0].Value + (double)c[2].Value),
		grammar.Body(Calc.E, Calc.Sub, Calc.E).Action(c => (double)c[0].Value - (double)c[2].Value),
		grammar.Body(Calc.E, Calc.Mul, Calc.E).Action(c => (double)c[0].Value * (double)c[2].Value),
		grammar.Body(Calc.E, Calc.Div, Calc.E).Action(c => (double)c[0].Value / (double)c[2].Value),
		grammar.Body(Calc.E, Calc.Pow, Calc.E).Action(c => Math.Pow((double)c[0].Value, (double)c[2].Value)),
		grammar.Body(Calc.LBrace, Calc.E, Calc.RBrace).Action(c => c[1].Value)
	);
	// 定义运算符优先级。
	grammar.DefineAssociativity(AssociativeType.Left, Calc.Add, Calc.Sub);
	grammar.DefineAssociativity(AssociativeType.Left, Calc.Mul, Calc.Div);
	grammar.DefineAssociativity(AssociativeType.Right, Calc.Pow);
	grammar.DefineAssociativity(AssociativeType.NonAssociate, Calc.Id);
	// 构造语法分析器。
	TokenParser<Calc> parser = grammar.GetParser();
	// 这里需要保证 reader 还并未读取。
	parser.Parse(reader);
	Console.WriteLine(parser.Result.Value);



## 请参见 ##

**参考**

 - [LexerRule&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1)
 - [ParserRule&lt;T&gt; 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.ParserRule`1)
 - [Cyjb.Compilers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)

**其它资源**

 - [《C# 词法分析器（七）总结》](http://www.cnblogs.com/cyjb/archive/p/LexerSummary.html)
 - [《C# 词法分析器（一）词法分析介绍》](http://www.cnblogs.com/cyjb/archive/p/LexerIntroduce.html)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
