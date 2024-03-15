# TokenParseErrorHandler(*T*) 委托
 

表示语法分析错误的事件处理器。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public delegate void TokenParseErrorHandler<T>(
	ITokenParser<T> parser,
	TokenParseError error
)
where T : struct, new()

```


#### 参数
&nbsp;<dl><dt>parser</dt><dd>Type: <a href="T_Cyjb_Text_ITokenParser_1">Cyjb.Text.ITokenParser</a>(*T*)<br />出现错误的语法分析器。</dd><dt>error</dt><dd>Type: <a href="T_Cyjb_Text_TokenParseError">Cyjb.Text.TokenParseError</a><br />错误信息</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd></dl>

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />