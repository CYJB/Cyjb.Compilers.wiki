# ParserController(*T*).FilterTokens 方法 
 

过滤指定的词法单元。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
protected virtual bool FilterTokens(
	Token<T> token
)
```


#### 参数
&nbsp;<dl><dt>token</dt><dd>Type: <a href="T_Cyjb_Text_Token_1">Cyjb.Text.Token</a>(<a href="T_Cyjb_Compilers_Parsers_ParserController_1">*T*</a>)<br />要过滤的词法单元。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果需要保留当前词法单元，则返回 `true`；否则返回 `false`。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserController_1">ParserController(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />