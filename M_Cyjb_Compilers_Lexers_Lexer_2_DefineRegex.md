# Lexer(*T*, *TController*).DefineRegex 方法 
 

定义一个指定名称的正则表达式。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public void DefineRegex(
	string name,
	string regex,
	RegexOptions options = RegexOptions.None
)
```


#### 参数
&nbsp;<dl><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />正则表达式的名称。</dd><dt>regex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />定义的正则表达式。</dd><dt>options (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">System.Text.RegularExpressions.RegexOptions</a><br />正则表达式的选项。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*name* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*regex* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexparseexception" target="_blank" rel="noopener noreferrer">RegexParseException</a></td><td>正则表达式解析失败。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_Lexer_2">Lexer(T, TController) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />