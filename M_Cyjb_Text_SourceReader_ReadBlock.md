# SourceReader.ReadBlock 方法 (SourceMark, SourceMark)
 

读取指定标记间的文本。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.14

## 语法

**C#**<br />
``` C#
public string ReadBlock(
	SourceMark start,
	SourceMark end
)
```


#### 参数
&nbsp;<dl><dt>start</dt><dd>Type: <a href="T_Cyjb_Text_SourceMark">Cyjb.Text.SourceMark</a><br />起始标记（包含）。</dd><dt>end</dt><dd>Type: <a href="T_Cyjb_Text_SourceMark">Cyjb.Text.SourceMark</a><br />结束标记（不包含）。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />指定标记间的文本。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>传入的标记已被释放。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>起始和结束标记的顺序不正确。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="Overload_Cyjb_Text_SourceReader_ReadBlock">ReadBlock 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />