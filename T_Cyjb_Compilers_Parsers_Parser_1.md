# Parser(*T*) 类
 

提供构造语法分析器的功能。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Compilers_Parsers_Parser_2">Cyjb.Compilers.Parsers.Parser</a>(*T*, <a href="T_Cyjb_Compilers_Parsers_ParserController_1">ParserController</a>(*T*))<br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Compilers.Parsers.Parser(T)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public sealed class Parser<T> : Parser<T, ParserController<T>>
where T : struct, new()

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd></dl>&nbsp;
The Parser(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_Parser_1__ctor">Parser(T)</a></td><td>
Initializes a new instance of the Parser(T) class</td></tr></table>&nbsp;
<a href="#parser(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_Parser_2_AddStart">AddStart</a></td><td>
将指定非终结符标标记为开始符号。
 (继承自 <a href="T_Cyjb_Compilers_Parsers_Parser_2">Parser(T, TController)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_Parser_2_DefineAssociativity">DefineAssociativity</a></td><td>
定义具有指定结合性的终结符集合，定义越晚优先级越高。
 (继承自 <a href="T_Cyjb_Compilers_Parsers_Parser_2">Parser(T, TController)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_Parser_2_DefineProduction">DefineProduction</a></td><td>
定义指定的产生式。
 (继承自 <a href="T_Cyjb_Compilers_Parsers_Parser_2">Parser(T, TController)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_Parser_2_GetData">GetData</a></td><td>
返回语法分析器的数据。
 (继承自 <a href="T_Cyjb_Compilers_Parsers_Parser_2">Parser(T, TController)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_Parser_2_GetFactory">GetFactory</a></td><td>
返回语法分析的工厂。
 (继承自 <a href="T_Cyjb_Compilers_Parsers_Parser_2">Parser(T, TController)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_Parser_2_GetStateDescription">GetStateDescription</a></td><td>
返回最近一次构造的词法分析器的状态描述信息。
 (继承自 <a href="T_Cyjb_Compilers_Parsers_Parser_2">Parser(T, TController)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#parser(*t*)-类">Back to Top</a>

## Remarks

泛型参数 *T* 一般是一个枚举类型，用于标识词法单元。 其中包含了所有终结符和非终结符的定义。关于语法分析的相关信息，请参考我的系列博文 <a href="http://www.cnblogs.com/cyjb/archive/p/ParserIntroduce.html" target="_blank" rel="noopener noreferrer">
            《C# 语法分析器（一）语法分析介绍》</a>。


## 示例
下面简单的构造一个数学算式的语法分析器： 
```
enum Calc { Id, Add, Sub, Mul, Div, Pow, LBrace, RBrace, E }
// 非终结符的定义。
Parser<Calc> parser = new();
// 定义产生式
parser.DefineProduction(Calc.E, Calc.Id).Action(c => c[0].Value);
parser.DefineProduction(Calc.E, Calc.E, Calc.Add, Calc.E)
    .Action(c => (double) c[0].Value! + (double) c[2].Value!);
parser.DefineProduction(Calc.E, Calc.E, Calc.Sub, Calc.E)
    .Action(c => (double) c[0].Value! - (double) c[2].Value!);
parser.DefineProduction(Calc.E, Calc.E, Calc.Mul, Calc.E)
    .Action(c => (double) c[0].Value! * (double) c[2].Value!);
parser.DefineProduction(Calc.E, Calc.E, Calc.Div, Calc.E)
    .Action(c => (double) c[0].Value! / (double) c[2].Value!);
parser.DefineProduction(Calc.E, Calc.E, Calc.Pow, Calc.E)
    .Action(c => Math.Pow((double) c[0].Value!, (double) c[2].Value!));
parser.DefineProduction(Calc.E, Calc.LBrace, Calc.E, Calc.RBrace)
    .Action(c => c[1].Value);
// 定义运算符优先级。
parser.DefineAssociativity(AssociativeType.Left, Calc.Add, Calc.Sub);
parser.DefineAssociativity(AssociativeType.Left, Calc.Mul, Calc.Div);
parser.DefineAssociativity(AssociativeType.Right, Calc.Pow);
parser.DefineAssociativity(AssociativeType.NonAssociate, Calc.Id);
IParserFactory<Calc> factory = parser.GetFactory();
// 解析词法单元序列。
ITokenizer<Calc> tokenizer = /* 创建词法分析器 */;
ITokenParser<Calc> parser = factory.CreateParser(tokenizer);
Console.WriteLine(parser.Parse().Value);
// 输出 166.0
```


## 参见


#### Reference
<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br /><a href="T_Cyjb_Compilers_Parsers_ParserData_1">Cyjb.Compilers.Parsers.ParserData(T)</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/ParserIntroduce.html" target="_blank" rel="noopener noreferrer">
            《C# 语法分析器（一）语法分析介绍》</a><br />