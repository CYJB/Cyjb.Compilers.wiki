# LexRegex 类
 

表示用于词法分析的正则表达式。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Compilers.RegularExpressions.LexRegex<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#继承层次">更多...</a>
**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public abstract class LexRegex : IEquatable<LexRegex>
```

The LexRegex type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex__ctor">LexRegex</a></td><td>
初始化 LexRegex 类的新实例。</td></tr></table>&nbsp;
<a href="#lexregex-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_RegularExpressions_LexRegex_Length">Length</a></td><td>
获取当前正则表达式匹配的字符串长度。</td></tr></table>&nbsp;
<a href="#lexregex-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Alternate">Alternate</a></td><td>
返回指定正则表达式的并联。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_AnyChar">AnyChar()</a></td><td>
返回表示处换行以外任意字符的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_AnyChar_1">AnyChar(Boolean)</a></td><td>
返回表示任意字符的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_BeginningOfLine">BeginningOfLine</a></td><td>
返回表示当前正则表达式从行的起始位置开始匹配的正则表达式。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_CheckRegex">CheckRegex</a></td><td>
检查正则表达式是否可以被嵌套。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Concat">Concat</a></td><td>
返回指定正则表达式的连接。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_EndOfLine">EndOfLine</a></td><td>
返回表示当前正则表达式要到达行的结束位置的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Equals">Equals(LexRegex)</a></td><td>
返回当前对象是否等于同一类型的另一对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Equals_1">Equals(Object)</a></td><td>
返回当前对象是否等于另一对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Object.Equals(Object)</a>.)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希值。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">Object.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Literal">Literal</a></td><td>
返回表示字符串的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_LiteralIgnoreCase">LiteralIgnoreCase(String)</a></td><td>
返回表示不区分大小写的字符串的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_LiteralIgnoreCase_1">LiteralIgnoreCase(String, Boolean)</a></td><td>
返回表示不区分大小写的字符串的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_LiteralIgnoreCase_2">LiteralIgnoreCase(String, CultureInfo)</a></td><td>
返回表示不区分大小写的字符串的正则表达式。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Optional">Optional</a></td><td>
返回表示当前正则表达式可选的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Parse">Parse(String, IDictionary(String, LexRegex))</a></td><td>
根据给定的字符串解析正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Parse_1">Parse(String, RegexOptions, IDictionary(String, LexRegex))</a></td><td>
根据给定的字符串解析正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Positive">Positive</a></td><td>
返回表示当前正则表达式的正闭包的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Repeat">Repeat(Int32)</a></td><td>
返回表示当前正则表达式重复多次的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Repeat_1">Repeat(Int32, Int32)</a></td><td>
返回表示当前正则表达式重复多次的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_RepeatMaxTimes">RepeatMaxTimes</a></td><td>
返回表示当前正则表达式至多重复 *maxTimes* 次的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_RepeatMinTimes">RepeatMinTimes</a></td><td>
返回表示当前正则表达式至少重复 *minTimes* 次的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Star">Star</a></td><td>
返回表示当前正则表达式的 Kleene 闭包的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Symbol">Symbol(Char)</a></td><td>
返回表示单个字符的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Symbol_1">Symbol(String)</a></td><td>
返回表示字符类的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Symbol_2">Symbol(String, RegexOptions)</a></td><td>
返回表示字符类的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_SymbolIgnoreCase">SymbolIgnoreCase(Char)</a></td><td>
返回表示单个不区分大小写的字符的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_SymbolIgnoreCase_1">SymbolIgnoreCase(Char, Boolean)</a></td><td>
返回表示单个不区分大小写的字符的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_SymbolIgnoreCase_2">SymbolIgnoreCase(Char, CultureInfo)</a></td><td>
返回表示单个不区分大小写的字符的正则表达式。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">Object.ToString()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Trailing">Trailing</a></td><td>
返回表示当前正则表达式要向前看指定内容的正则表达式。</td></tr></table>&nbsp;
<a href="#lexregex-类">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_op_Equality">Equality</a></td><td>
返回指定的 LexRegex 是否相等。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_op_Inequality">Inequality</a></td><td>
返回指定的 LexRegex 是否不相等。</td></tr></table>&nbsp;
<a href="#lexregex-类">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_Compilers_RegularExpressions_LexRegex_EOF">EOF</a></td><td>
表示文件结束的正则表达式，只能用于先前看表达式中。</td></tr></table>&nbsp;
<a href="#lexregex-类">Back to Top</a>

## Remarks
这里的正则表达式，与 <a href="https://docs.microsoft.com/zh-cn/dotnet/standard/base-types/regular-expressions" target="_blank" rel="noopener noreferrer">
            .NET 正则表达式</a>不同，它是专门用于定义词法的。更多信息请参考我的系列博文 <a href="http://www.cnblogs.com/cyjb/archive/p/LexerRegex.html" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（三）正则表达式》</a>。

## 参见


#### Reference
<a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/LexerRegex.html" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（三）正则表达式》</a><br />

## 继承层次<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Compilers.RegularExpressions.LexRegex<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Compilers_RegularExpressions_AlternationExp">Cyjb.Compilers.RegularExpressions.AlternationExp</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Compilers_RegularExpressions_AnchorExp">Cyjb.Compilers.RegularExpressions.AnchorExp</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Compilers_RegularExpressions_CharClassExp">Cyjb.Compilers.RegularExpressions.CharClassExp</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Compilers_RegularExpressions_ConcatenationExp">Cyjb.Compilers.RegularExpressions.ConcatenationExp</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Compilers_RegularExpressions_EndOfFileExp">Cyjb.Compilers.RegularExpressions.EndOfFileExp</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Compilers_RegularExpressions_LiteralExp">Cyjb.Compilers.RegularExpressions.LiteralExp</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Compilers_RegularExpressions_QuantifierExp">Cyjb.Compilers.RegularExpressions.QuantifierExp</a><br />