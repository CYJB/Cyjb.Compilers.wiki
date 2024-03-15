# Lexer(*T*, *TController*) 类
 

提供构造词法分析器的功能。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Compilers.Lexers.Lexer(T, TController)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Compilers_Lexers_Lexer_1">Cyjb.Compilers.Lexers.Lexer(T)</a><br />
**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public class Lexer<T, TController>
where T : struct, new()
where TController : new(), LexerController<T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd><dt>TController</dt><dd>词法分析控制器的类型。</dd></dl>&nbsp;
The Lexer(T, TController) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2__ctor">Lexer(T, TController)</a></td><td>
初始化 Lexer(T, TController) 类的新实例。</td></tr></table>&nbsp;
<a href="#lexer(*t*,-*tcontroller*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_Lexers_Lexer_2_Contexts">Contexts</a></td><td>
获取词法分析器上下文列表。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_Lexers_Lexer_2_TerminalMerge">TerminalMerge</a></td><td>
获取终结符的合并信息。</td></tr></table>&nbsp;
<a href="#lexer(*t*,-*tcontroller*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2_DefineContext">DefineContext</a></td><td>
定义一个新的词法分析器的上下文。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2_DefineInclusiveContext">DefineInclusiveContext</a></td><td>
定义一个新的词法分析器的包含型上下文。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2_DefineRegex">DefineRegex</a></td><td>
定义一个指定名称的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2_DefineSymbol">DefineSymbol</a></td><td>
定义使用指定正则表达式的终结符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2_GetCharClassDescription">GetCharClassDescription</a></td><td>
返回最近一次构造的 DFA 的字符类描述信息。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2_GetData">GetData</a></td><td>
返回词法分析的数据。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2_GetFactory">GetFactory</a></td><td>
返回词法分析的工厂。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_Lexer_2_GetStateDescription">GetStateDescription</a></td><td>
返回最近一次构造的 DFA 的状态描述信息。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#lexer(*t*,-*tcontroller*)-类">Back to Top</a>

## Remarks

泛型参数 *T* 一般是一个枚举类型，用于标识词法单元。

对于词法分析中的冲突，总是选择最长的词素。如果最长的词素可以与多个模式匹配， 则选择最先被定义的模式。关于词法分析的相关信息，请参考我的系列博文 <a href="http://www.cnblogs.com/cyjb/archive/p/LexerIntroduce.html" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（一）词法分析介绍》</a>，词法分析器的使用指南请参见 <a href="http://www.cnblogs.com/cyjb/archive/p/LexerSummary.html" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（七）总结》</a>。


## 示例
下面简单的构造一个数学算式的词法分析器： 
```
enum Calc { Id, Add, Sub, Mul, Div, Pow, LBrace, RBrace }
Lexer<Calc> lexer = new Lexer<Calc>();
// 终结符的定义。
lexer.DefineSymbol("[0-9]+").Kind(Calc.Id).Action(c => c.Accept(double.Parse(c.Text)));
lexer.DefineSymbol("\\+").Kind(Calc.Add);
lexer.DefineSymbol("\\-").Kind(Calc.Sub);
lexer.DefineSymbol("\\*").Kind(Calc.Mul);
lexer.DefineSymbol("\\/").Kind(Calc.Div);
lexer.DefineSymbol("\\^").Kind(Calc.Pow);
lexer.DefineSymbol("\\(").Kind(Calc.LBrace);
lexer.DefineSymbol("\\)").Kind(Calc.RBrace);
// 吃掉所有空白。
lexer.DefineSymbol("\\s");
ILexerFactory<Calc> lexerFactory = lexer.GetFactory();
// 要分析的源文件。
string source = "1 + 20 * 3 / 4*(5+6)";
ITokenizer<Calc> tokenizer = lexerFactory.CreateTokenizer(source);
// 构造词法分析器。
foreach (Token<Calc> token in tokenizer)
{
    Console.WriteLine(token);
}
```


## 参见


#### Reference
<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/LexerIntroduce.html" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（一）词法分析介绍》</a><br /><a href="http://www.cnblogs.com/cyjb/archive/p/LexerSummary.html" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（七）总结》</a><br />