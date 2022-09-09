# ContextData(*T*) 类
 

表示词法分析中上下文的数据。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Compilers.Lexers.ContextData(T)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class ContextData<T>
where T : struct, new()

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd></dl>&nbsp;
The ContextData(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_ContextData_1__ctor">ContextData(T)</a></td><td>
使用指定的上下文数据初始化 ContextData(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#contextdata(*t*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_Lexers_ContextData_1_EofAction">EofAction</a></td><td>
上下文的 EOF 动作。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_Lexers_ContextData_1_Index">Index</a></td><td>
上下文的索引。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Compilers_Lexers_ContextData_1_Label">Label</a></td><td>
上下文的标签。</td></tr></table>&nbsp;
<a href="#contextdata(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#contextdata(*t*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />