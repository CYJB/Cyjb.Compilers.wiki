# IParserFactory(*T*).CreateParser 方法 
 

创建分析指定的词法单元序列语法分析器。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.11

## 语法

**C#**<br />
``` C#
ITokenParser<T> CreateParser(
	ITokenizer<T> tokens
)
```


#### 参数
&nbsp;<dl><dt>tokens</dt><dd>Type: <a href="T_Cyjb_Text_ITokenizer_1">Cyjb.Text.ITokenizer</a>(<a href="T_Cyjb_Compilers_Parsers_IParserFactory_1">*T*</a>)<br />要分析的词法单元序列。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_ITokenParser_1">ITokenParser</a>(<a href="T_Cyjb_Compilers_Parsers_IParserFactory_1">*T*</a>)<br />指定词法单元序列的语法分析器。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*tokens* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_IParserFactory_1">IParserFactory(T) 接口</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />