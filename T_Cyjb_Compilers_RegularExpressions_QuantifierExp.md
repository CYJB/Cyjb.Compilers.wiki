# QuantifierExp 类
 

表示指示数量的正则表达式。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">Cyjb.Compilers.RegularExpressions.LexRegex</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Compilers.RegularExpressions.QuantifierExp<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public sealed class QuantifierExp : LexRegex
```

The QuantifierExp type exposes the following members.


## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_RegularExpressions_QuantifierExp_InnerExpression">InnerExpression</a></td><td>
获取内部正则表达式。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_RegularExpressions_QuantifierExp_Length">Length</a></td><td>
获取当前正则表达式匹配的字符串长度。
 (重写 <a href="P_Cyjb_Compilers_RegularExpressions_LexRegex_Length">LexRegex.Length</a>.)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_RegularExpressions_QuantifierExp_MaxTimes">MaxTimes</a></td><td>
获取内部正则表达式的最多重复次数。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_RegularExpressions_QuantifierExp_MinTimes">MinTimes</a></td><td>
获取内部正则表达式的最少重复次数。</td></tr></table>&nbsp;
<a href="#quantifierexp-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_BeginningOfLine">BeginningOfLine</a></td><td>
返回表示当前正则表达式从行的起始位置开始匹配的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_EndOfLine">EndOfLine</a></td><td>
返回表示当前正则表达式要到达行的结束位置的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_QuantifierExp_Equals">Equals(LexRegex)</a></td><td>
返回当前对象是否等于同一类型的另一对象。
 (重写 <a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Equals">LexRegex.Equals(LexRegex)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Equals_1">Equals(Object)</a></td><td>
返回当前对象是否等于另一对象。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_QuantifierExp_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希值。
 (重写 <a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_GetHashCode">LexRegex.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Optional">Optional</a></td><td>
返回表示当前正则表达式可选的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Positive">Positive</a></td><td>
返回表示当前正则表达式的正闭包的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Repeat">Repeat(Int32)</a></td><td>
返回表示当前正则表达式重复多次的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Repeat_1">Repeat(Int32, Int32)</a></td><td>
返回表示当前正则表达式重复多次的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_RepeatMaxTimes">RepeatMaxTimes</a></td><td>
返回表示当前正则表达式至多重复 *maxTimes* 次的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_RepeatMinTimes">RepeatMinTimes</a></td><td>
返回表示当前正则表达式至少重复 *minTimes* 次的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Star">Star</a></td><td>
返回表示当前正则表达式的 Kleene 闭包的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_RegularExpressions_LexRegex_Trailing">Trailing</a></td><td>
返回表示当前正则表达式要向前看指定内容的正则表达式。
 (继承自 <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>。)</td></tr></table>&nbsp;
<a href="#quantifierexp-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions 命名空间</a><br />