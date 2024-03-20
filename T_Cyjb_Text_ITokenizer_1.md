# ITokenizer(*T*) 接口
 

表示一个词法分析器。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public interface ITokenizer<T> : IDisposable, 
	IEnumerable<Token<T>>, IEnumerable
where T : struct, new()

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd></dl>&nbsp;
The ITokenizer(T) type exposes the following members.


## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_ITokenizer_1_SharedContext">SharedContext</a></td><td>
获取或设置共享的上下文对象。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_ITokenizer_1_Status">Status</a></td><td>
获取词法分析器的解析状态。</td></tr></table>&nbsp;
<a href="#itokenizer(*t*)-接口">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_ITokenizer_1_Cancel">Cancel</a></td><td>
取消后续词法分析。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.idisposable.dispose#system-idisposable-dispose" target="_blank" rel="noopener noreferrer">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (继承自 <a href="https://learn.microsoft.com/dotnet/api/system.idisposable" target="_blank" rel="noopener noreferrer">IDisposable</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1.getenumerator#system-collections-generic-ienumerable-1-getenumerator" target="_blank" rel="noopener noreferrer">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">IEnumerable</a>(<a href="T_Cyjb_Text_Token_1">Token</a>(*T*))。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_ITokenizer_1_Read">Read</a></td><td>
读取输入流中的下一个词法单元并提升输入流的字符位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_ITokenizer_1_Reset">Reset</a></td><td>
重置词法分析的状态，允许在结束/取消后继续进行分析。</td></tr></table>&nbsp;
<a href="#itokenizer(*t*)-接口">Back to Top</a>

## 事件
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共事件](media/pubevent.gif "公共事件")</td><td><a href="E_Cyjb_Text_ITokenizer_1_TokenizeError">TokenizeError</a></td><td>
词法分析错误的事件。</td></tr></table>&nbsp;
<a href="#itokenizer(*t*)-接口">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br /><a href="T_Cyjb_Text_Token_1">Cyjb.Text.Token(T)</a><br />