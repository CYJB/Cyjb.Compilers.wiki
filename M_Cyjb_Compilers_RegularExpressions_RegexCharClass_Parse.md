# RegexCharClass.Parse 方法 
 

从正则表达式的字符类模式获取 <a href="T_Cyjb_Compilers_RegularExpressions_RegexCharClass">RegexCharClass</a> 对象。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public static RegexCharClass Parse(
	string pattern,
	RegexOptions option = RegexOptions.None
)
```


#### 参数
&nbsp;<dl><dt>pattern</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />字符类模式。</dd><dt>option (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">System.Text.RegularExpressions.RegexOptions</a><br />正则表达式的选项。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Compilers_RegularExpressions_RegexCharClass">RegexCharClass</a><br /><a href="T_Cyjb_Compilers_RegularExpressions_RegexCharClass">RegexCharClass</a> 对象。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*pattern* 为 `null`。</td></tr></table>

## Remarks
支持的正则表达式选项有 <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">IgnoreCase</a>、 <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">Singleline</a>、<a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">IgnorePatternWhitespace</a>、 <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">ECMAScript</a> 和 <a href="https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regexoptions" target="_blank" rel="noopener noreferrer">CultureInvariant</a>。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_RegularExpressions_RegexCharClass">RegexCharClass 类</a><br /><a href="N_Cyjb_Compilers_RegularExpressions">Cyjb.Compilers.RegularExpressions 命名空间</a><br />