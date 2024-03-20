# LexRegex.Parse 方法 (String, RegexOptions, IDictionary(String, LexRegex))
 

根据给定的字符串解析正则表达式。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public static LexRegex Parse(
	string pattern,
	RegexOptions option,
	IDictionary<string, LexRegex>? regexDef = null
)
```


#### 参数
&nbsp;<dl><dt>pattern</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />正则表达式的模式字符串。</dd><dt>option</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">System.Text.RegularExpressions.RegexOptions</a><br />正则表达式的选项。</dd><dt>regexDef (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.idictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IDictionary</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a>)<br />正则表达式的定义。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a><br />解析得到的正则表达式。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*pattern* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexparseexception" target="_blank" rel="noopener noreferrer">RegexParseException</a></td><td>正则表达式解析失败。</td></tr></table>

## Remarks
支持的正则表达式选项有 <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">IgnoreCase</a>、 <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">Singleline</a>、<a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">IgnorePatternWhitespace</a>、 <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">ECMAScript</a> 和 <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">CultureInvariant</a>。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex 类</a><br /><a href="Overload_Cyjb_Compilers_RegularExpressions_LexRegex_Parse">Parse 重载</a><br /><a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions 命名空间</a><br />