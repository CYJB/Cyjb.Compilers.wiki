# TokenizeErrorHandler(*T*) 委托
 

表示词法分析错误的事件处理器。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public delegate void TokenizeErrorHandler<T>(
	ITokenizer<T> tokenizer,
	TokenizeError error
)
where T : struct, new()

```


#### 参数
&nbsp;<dl><dt>tokenizer</dt><dd>Type: <a href="T_Cyjb_Text_ITokenizer_1">Cyjb.Text.ITokenizer</a>(*T*)<br />出现错误的词法分析器。</dd><dt>error</dt><dd>Type: <a href="T_Cyjb_Text_TokenizeError">Cyjb.Text.TokenizeError</a><br />错误信息</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd></dl>

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />