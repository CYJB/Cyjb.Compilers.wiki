# SourceReader.GetLinePositionSpan 方法 
 

返回指定文本范围的行列位置范围，需要提前 <a href="M_Cyjb_Text_SourceReader_UseLineLocator">UseLineLocator(Int32)</a>。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_LinePositionSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.LinePositionSpan</a> GetLinePositionSpan(
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span
)
```


#### 参数
&nbsp;<dl><dt>span</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />要检查行列位置的文本范围。</dd></dl>

#### 返回值
Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_LinePositionSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.LinePositionSpan</a><br />指定文本范围的行列位置范围。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidoperationexception" target="_blank" rel="noopener noreferrer">InvalidOperationException</a></td><td>未提前调用 <a href="M_Cyjb_Text_SourceReader_UseLineLocator">UseLineLocator(Int32)</a>。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />