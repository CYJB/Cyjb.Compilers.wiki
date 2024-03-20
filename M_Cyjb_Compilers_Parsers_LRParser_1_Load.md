# LRParser(*T*).Load 方法 
 

加载指定的词法分析器。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public void Load(
	ITokenizer<T> tokenizer
)
```


#### 参数
&nbsp;<dl><dt>tokenizer</dt><dd>Type: <a href="T_Cyjb_Text_ITokenizer_1">Cyjb.Text.ITokenizer</a>(<a href="T_Cyjb_Compilers_Parsers_LRParser_1">*T*</a>)<br />要加载的词法分析器。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*tokenizer* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_LRParser_1">LRParser(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />