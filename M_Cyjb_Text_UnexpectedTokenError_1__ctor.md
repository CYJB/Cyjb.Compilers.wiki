# UnexpectedTokenError(*T*) 构造函数 
 

使用非预期的词法单元列表初始化 <a href="T_Cyjb_Text_UnexpectedTokenError_1">UnexpectedTokenError(T)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public UnexpectedTokenError(
	Token<T> token,
	IReadOnlySet<T> expecting
)
```


#### 参数
&nbsp;<dl><dt>token</dt><dd>Type: <a href="T_Cyjb_Text_Token_1">Cyjb.Text.Token</a>(<a href="T_Cyjb_Text_UnexpectedTokenError_1">*T*</a>)<br />非预期的词法单元。</dd><dt>expecting</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlyset-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IReadOnlySet</a>(<a href="T_Cyjb_Text_UnexpectedTokenError_1">*T*</a>)<br />预期的词法单元类型。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Text_UnexpectedTokenError_1">UnexpectedTokenError(T) 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />