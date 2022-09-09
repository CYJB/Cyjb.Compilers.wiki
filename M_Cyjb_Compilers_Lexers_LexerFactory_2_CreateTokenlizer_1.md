# LexerFactory(*T*, *TController*).CreateTokenlizer 方法 (String)
 

创建分析指定源文件的词法分析器。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public Tokenlizer<T> CreateTokenlizer(
	string source
)
```


#### 参数
&nbsp;<dl><dt>source</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要读取的源文件。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_Tokenlizer_1">Tokenlizer</a>(<a href="T_Cyjb_Compilers_Lexers_LexerFactory_2">*T*</a>)<br />指定源文件的词法分析器。

#### 实现
<a href="M_Cyjb_Compilers_Lexers_ILexerFactory_1_CreateTokenlizer_1">ILexerFactory(T).CreateTokenlizer(String)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*source* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerFactory_2">LexerFactory(T, TController) 类</a><br /><a href="Overload_Cyjb_Compilers_Lexers_LexerFactory_2_CreateTokenlizer">CreateTokenlizer 重载</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />