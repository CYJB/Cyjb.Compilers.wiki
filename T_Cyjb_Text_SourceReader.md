# SourceReader 类
 

表示支持字符回退的源文件读取器。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Text.SourceReader<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public sealed class SourceReader : IDisposable
```

The SourceReader type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader__ctor_2">SourceReader(String)</a></td><td>
使用指定的文本内容初始化 SourceReader 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader__ctor">SourceReader(StringView)</a></td><td>
使用指定的字符串视图初始化 SourceReader 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader__ctor_1">SourceReader(TextReader, Int32)</a></td><td>
使用指定的字符读取器初始化 SourceReader 类的新实例。</td></tr></table>&nbsp;
<a href="#sourcereader-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_SourceReader_End">End</a></td><td>
获取或设置结束读取的位置。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_SourceReader_Index">Index</a></td><td>
获取或设置当前的字符索引。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_SourceReader_IsLineStart">IsLineStart</a></td><td>
返回当前是否位于行首。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_SourceReader_Locator">Locator</a></td><td>
获取关联到的行列定位器。</td></tr></table>&nbsp;
<a href="#sourcereader-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Accept">Accept</a></td><td>
将当前位置之前的数据全部丢弃，并返回被丢弃的数据。之后的 <a href="M_Cyjb_Text_SourceReader_Unget">Unget()</a> 操作至多回退到当前位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_AcceptToken__1">AcceptToken(T)</a></td><td>
将当前位置之前的数据全部丢弃，并以 <a href="T_Cyjb_Text_Token_1">Token(T)</a> 的形式返回被丢弃的数据。 之后的 <a href="M_Cyjb_Text_SourceReader_Unget">Unget()</a> 操作至多回退到当前位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Close">Close</a></td><td>
关闭 SourceReader 对象和基础字符读取器，并释放与读取器关联的所有系统资源。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Dispose">Dispose</a></td><td>
执行与释放或重置非托管资源相关的应用程序定义的任务。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Drop">Drop</a></td><td>
将当前位置之前的数据全部丢弃，之后的 <a href="M_Cyjb_Text_SourceReader_Unget">Unget()</a> 操作至多回退到当前位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_GetLinePositionSpan">GetLinePositionSpan</a></td><td>
返回指定文本范围的行列位置范围，需要提前 <a href="M_Cyjb_Text_SourceReader_UseLineLocator">UseLineLocator(Int32)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_GetPosition">GetPosition</a></td><td>
返回指定索引的行列位置，需要提前 <a href="M_Cyjb_Text_SourceReader_UseLineLocator">UseLineLocator(Int32)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_GetReadedText">GetReadedText</a></td><td>
返回当前位置之前的数据。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Mark">Mark</a></td><td>
标记源文件的当前位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Peek">Peek()</a></td><td>
返回下一个可用的字符，但不使用它。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Peek_1">Peek(Int32)</a></td><td>
返回文本读取器中之后的 *offset* 偏移的字符，但不使用它。 `Peek(0)` 等价于 <a href="M_Cyjb_Text_SourceReader_Peek">Peek()</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Read">Read()</a></td><td>
读取文本读取器中的下一个字符并使该字符的位置提升一个字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Read_1">Read(Int32)</a></td><td>
读取文本读取器中之后的 *offset* 偏移的字符，并使该字符的位置提升。 `Read(0)` 等价于 <a href="M_Cyjb_Text_SourceReader_Read">Read()</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_ReadBlock_1">ReadBlock(Int32, Int32)</a></td><td>
读取指定范围的文本。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_ReadBlock">ReadBlock(SourceMark, SourceMark)</a></td><td>
读取指定标记间的文本。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Release">Release</a></td><td>
释放指定的源文件位置标记。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Unget">Unget()</a></td><td>
回退最后被读取的字符，只有之前的数据未被丢弃时才可以进行回退。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_Unget_1">Unget(Int32)</a></td><td>
回退 *count* 个字符，只有之前的数据未被丢弃时才可以进行回退。 `Unget(1)` 等价于 <a href="M_Cyjb_Text_SourceReader_Unget">Unget()</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_SourceReader_UseLineLocator">UseLineLocator</a></td><td>
开启行列定位功能，允许通过 <a href="M_Cyjb_Text_SourceReader_GetPosition">GetPosition(Int32)</a> 获取指定索引的行列位置。 需要在读取字符之前设置。</td></tr></table>&nbsp;
<a href="#sourcereader-类">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_Text_SourceReader_InvalidCharacter">InvalidCharacter</a></td><td>
用于表示到达流结尾的字符。</td></tr></table>&nbsp;
<a href="#sourcereader-类">Back to Top</a>

## Remarks
SourceReader 类中，包含一个环形字符缓冲区， 关于环形字符缓冲区的详细解释，请参见我的 C# 词法分析器系列博文 <a href="http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（二）输入缓冲和代码定位》</a>。

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（二）输入缓冲和代码定位》</a><br />