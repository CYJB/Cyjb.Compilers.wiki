# SourceReader.Read 方法 (Int32)
 

读取文本读取器中之后的 *offset* 偏移的字符，并使该字符的位置提升。 `Read(0)` 等价于 <a href="M_Cyjb_Text_SourceReader_Read">Read()</a>。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public char Read(
	int offset
)
```


#### 参数
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要读取的偏移。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a><br />文本读取器中之后的 *offset* 偏移的字符， 或为 <a href="F_Cyjb_Text_SourceReader_InvalidCharacter">InvalidCharacter</a>（如果没有更多的可用字符）。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.objectdisposedexception" target="_blank" rel="noopener noreferrer">ObjectDisposedException</a></td><td>当前 <a href="T_Cyjb_Text_SourceReader">SourceReader</a> 已关闭。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*offset* 小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="Overload_Cyjb_Text_SourceReader_Read">Read 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />