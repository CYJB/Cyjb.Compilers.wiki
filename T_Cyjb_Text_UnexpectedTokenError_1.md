# UnexpectedTokenError(*T*) 类
 

表示发现非预期的词法单元的错误。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Text_TokenParseError">Cyjb.Text.TokenParseError</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Text.UnexpectedTokenError(T)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.14

## 语法

**C#**<br />
``` C#
public class UnexpectedTokenError<T> : TokenParseError
where T : struct, new()

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>语法节点标识符的类型，必须是一个枚举类型。</dd></dl>&nbsp;
The UnexpectedTokenError(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_UnexpectedTokenError_1__ctor">UnexpectedTokenError(T)</a></td><td>
使用非预期的词法单元列表初始化 UnexpectedTokenError(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#unexpectedtokenerror(*t*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_UnexpectedTokenError_1_Expecting">Expecting</a></td><td>
获取预期的词法单元类型。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_UnexpectedTokenError_1_LinePositionSpan">LinePositionSpan</a></td><td>
获取语法分析错误的行列位置范围。
 (重写 <a href="P_Cyjb_Text_TokenParseError_LinePositionSpan">TokenParseError.LinePositionSpan</a>.)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_UnexpectedTokenError_1_Span">Span</a></td><td>
获取语法分析错误的范围。
 (重写 <a href="P_Cyjb_Text_TokenParseError_Span">TokenParseError.Span</a>.)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_UnexpectedTokenError_1_Token">Token</a></td><td>
获取非预期的词法单元。</td></tr></table>&nbsp;
<a href="#unexpectedtokenerror(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TokenParseError_Equals_1">Equals(Object)</a></td><td>
返回当前对象是否等于另一对象。
 (继承自 <a href="T_Cyjb_Text_TokenParseError">TokenParseError</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_UnexpectedTokenError_1_Equals">Equals(TokenParseError)</a></td><td>
返回当前对象是否等于同一类型的另一对象。
 (重写 <a href="M_Cyjb_Text_TokenParseError_Equals">TokenParseError.Equals(TokenParseError)</a>.)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_UnexpectedTokenError_1_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希值。
 (重写 <a href="M_Cyjb_Text_TokenParseError_GetHashCode">TokenParseError.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_UnexpectedTokenError_1_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#unexpectedtokenerror(*t*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />