# LexRegex.Symbol 方法 (String, RegexOptions)
 

返回表示字符类的正则表达式。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public static LexRegex Symbol(
	string pattern,
	RegexOptions options
)
```


#### 参数
&nbsp;<dl><dt>pattern</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />正则表达式表示的字符类的模式。</dd><dt>options</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">System.Text.RegularExpressions.RegexOptions</a><br />解析模式使用的正则表达式选项。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex</a><br />表示字符类的正则表达式。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*pattern* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">LexRegex 类</a><br /><a href="Overload_Cyjb_Compilers_RegularExpressions_LexRegex_Symbol">Symbol 重载</a><br /><a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions 命名空间</a><br />