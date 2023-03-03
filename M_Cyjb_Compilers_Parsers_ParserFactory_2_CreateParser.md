# ParserFactory(*T*, *TController*).CreateParser 方法 
 

创建分析指定的词法单元序列语法分析器。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.14

## 语法

**C#**<br />
``` C#
public ITokenParser<T> CreateParser(
	ITokenizer<T> tokenizer
)
```


#### 参数
&nbsp;<dl><dt>tokenizer</dt><dd>Type: <a href="T_Cyjb_Text_ITokenizer_1">Cyjb.Text.ITokenizer</a>(<a href="T_Cyjb_Compilers_Parsers_ParserFactory_2">*T*</a>)<br />要分析的词法单元序列。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_ITokenParser_1">ITokenParser</a>(<a href="T_Cyjb_Compilers_Parsers_ParserFactory_2">*T*</a>)<br />指定词法单元序列的语法分析器。

#### 实现
<a href="M_Cyjb_Compilers_Parsers_IParserFactory_1_CreateParser">IParserFactory(T).CreateParser(ITokenizer(T))</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*tokenizer* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserFactory_2">ParserFactory(T, TController) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />