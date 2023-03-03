# Token(*T*) 结构
 

表示一个词法单元。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.14

## 语法

**C#**<br />
``` C#
public readonly struct Token<T> : IEquatable<Token<T>>
where T : struct, new()

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd></dl>&nbsp;
The Token(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_Token_1__ctor_2">Token(T)(T, String, Object)</a></td><td>
使用词法单元的相关信息初始化 Token(T) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_Token_1__ctor_1">Token(T)(T, String, TextSpan, Object)</a></td><td>
使用词法单元的相关信息初始化 Token(T) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_Token_1__ctor">Token(T)(T, String, TextSpan, LineLocator, Object)</a></td><td>
使用词法单元的相关信息初始化 Token(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#token(*t*)-结构">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_Token_1_IsEndOfFile">IsEndOfFile</a></td><td>
获取当前是否是表示文件结束的词法单元。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_Token_1_Kind">Kind</a></td><td>
获取词法单元的类型。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_Token_1_LinePositionSpan">LinePositionSpan</a></td><td>
获取词法单元的行列位置范围。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_Token_1_Locator">Locator</a></td><td>
获取关联到的行定位器。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_Token_1_Span">Span</a></td><td>
获取词法单元的范围。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_Token_1_Text">Text</a></td><td>
获取词法单元的文本。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_Token_1_Value">Value</a></td><td>
获取词法单元的值。</td></tr></table>&nbsp;
<a href="#token(*t*)-结构">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_Token_1_Combine_2">Combine(IEnumerable(Token(T)))</a></td><td>
拼接指定的词法单元。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_Token_1_Combine_1">Combine(Token(T)[])</a></td><td>
拼接指定的词法单元。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_Token_1_Combine">Combine(Token(T), Token(T))</a></td><td>
拼接指定的词法单元。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_Token_1_Equals_1">Equals(Object)</a></td><td>
返回当前对象是否等于另一对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_Token_1_Equals">Equals(Token(T))</a></td><td>
返回当前对象是否等于同一类型的另一对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_Token_1_GetDisplayName">GetDisplayName</a></td><td>
返回指定词法单元类型的显示名称。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_Token_1_GetEndOfFile">GetEndOfFile</a></td><td>
返回表示文件结束的词法单元。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_Token_1_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希值。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_Token_1_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#token(*t*)-结构">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_Token_1_op_Equality">Equality</a></td><td>
返回指定的 Token(T) 是否相等。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_Token_1_op_Inequality">Inequality</a></td><td>
返回指定的 Token(T) 是否不相等。</td></tr></table>&nbsp;
<a href="#token(*t*)-结构">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_Text_Token_1_EndOfFile">EndOfFile</a></td><td>
表示文件结束的词法单元标识符。</td></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_Text_Token_1_SpanComparer">SpanComparer</a></td><td>
词法单元的位置比较器。</td></tr></table>&nbsp;
<a href="#token(*t*)-结构">Back to Top</a>

## Remarks
使用 *T* 的特殊值 `-1` 用于表示文件结束。

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />