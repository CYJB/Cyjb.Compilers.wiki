# EnumerableTokenizer(*T*) 类
 

提供将 <a href="T_Cyjb_Text_Token_1">Token(T)</a> 枚举封装为词法分析器的能力。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Text.EnumerableTokenizer(T)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public sealed class EnumerableTokenizer<T> : ITokenizer<T>, 
	IDisposable, IEnumerable<Token<T>>, IEnumerable
where T : struct, new()

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd></dl>&nbsp;
The EnumerableTokenizer(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_EnumerableTokenizer_1__ctor_1">EnumerableTokenizer(T)(IEnumerable(Token(T)))</a></td><td>
使用指定的词法单元枚举初始化 EnumerableTokenizer(T) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_EnumerableTokenizer_1__ctor">EnumerableTokenizer(T)(Token(T)[])</a></td><td>
使用指定的词法单元列表初始化 EnumerableTokenizer(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#enumerabletokenizer(*t*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_EnumerableTokenizer_1_SharedContext">SharedContext</a></td><td>
获取或设置共享的上下文对象。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_EnumerableTokenizer_1_Status">Status</a></td><td>
获取词法分析器的解析状态。</td></tr></table>&nbsp;
<a href="#enumerabletokenizer(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_EnumerableTokenizer_1_Cancel">Cancel</a></td><td>
取消后续词法分析。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_EnumerableTokenizer_1_Dispose">Dispose</a></td><td>
执行与释放或重置非托管资源相关的应用程序定义的任务。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_EnumerableTokenizer_1_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问集合的枚举器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_EnumerableTokenizer_1_Read">Read</a></td><td>
读取输入流中的下一个词法单元并提升输入流的字符位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_EnumerableTokenizer_1_Reset">Reset</a></td><td>
重置词法分析的状态，允许在结束/取消后继续进行分析。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#enumerabletokenizer(*t*)-类">Back to Top</a>

## 事件
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共事件](media/pubevent.gif "公共事件")</td><td><a href="E_Cyjb_Text_EnumerableTokenizer_1_TokenizeError">TokenizeError</a></td><td>
词法分析错误的事件。</td></tr></table>&nbsp;
<a href="#enumerabletokenizer(*t*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />