# SourceReader 构造函数 (TextReader, Int32)
 

使用指定的字符读取器初始化 <a href="T_Cyjb_Text_SourceReader">SourceReader</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public SourceReader(
	TextReader reader,
	int bufferSize = 0
)
```


#### 参数
&nbsp;<dl><dt>reader</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.textreader" target="_blank" rel="noopener noreferrer">System.IO.TextReader</a><br />用于读取源文件的字符读取器。</dd><dt>bufferSize (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />读取文本的缓冲区尺寸。 默认为 `0`，表示不限制缓冲区大小，内存消耗较大但性能高； 其他值会限制每块缓冲区的大小，当不在使用相关 <a href="T_Cyjb_Text_Token_1">Token(T)</a> 后可以释放缓冲区节约内容， 缓冲区不宜设置太小，否则容易影响性能，可以考虑设置为 0x1000 或更高。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*reader* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="Overload_Cyjb_Text_SourceReader__ctor">SourceReader 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />