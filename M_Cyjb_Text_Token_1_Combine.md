# Token(*T*).Combine 方法 (Token(*T*), Token(*T*))
 

拼接指定的词法单元。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.14

## 语法

**C#**<br />
``` C#
public static Token<T> Combine(
	Token<T> first,
	Token<T> second
)
```


#### 参数
&nbsp;<dl><dt>first</dt><dd>Type: <a href="T_Cyjb_Text_Token_1">Cyjb.Text.Token</a>(<a href="T_Cyjb_Text_Token_1">*T*</a>)<br />要拼接的第一个词法单元。</dd><dt>second</dt><dd>Type: <a href="T_Cyjb_Text_Token_1">Cyjb.Text.Token</a>(<a href="T_Cyjb_Text_Token_1">*T*</a>)<br />要拼接的第二个词法单元。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_Token_1">Token</a>(<a href="T_Cyjb_Text_Token_1">*T*</a>)<br />两个词法单元的拼接结果。

## Remarks
会使用首个词法单元的类型和值。

## 参见


#### Reference
<a href="T_Cyjb_Text_Token_1">Token(T) 结构</a><br /><a href="Overload_Cyjb_Text_Token_1_Combine">Combine 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />