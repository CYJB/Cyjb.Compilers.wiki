# Token(*T*).Combine 方法 (IEnumerable(Token(*T*)))
 

拼接指定的词法单元。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.11

## 语法

**C#**<br />
``` C#
public static Token<T> Combine(
	IEnumerable<Token<T>> tokens
)
```


#### 参数
&nbsp;<dl><dt>tokens</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="T_Cyjb_Text_Token_1">Token</a>(<a href="T_Cyjb_Text_Token_1">*T*</a>))<br />要拼接的词法单元。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_Token_1">Token</a>(<a href="T_Cyjb_Text_Token_1">*T*</a>)<br />指定词法单元的拼接结果。

## Remarks
会使用首个词法单元的类型和值。

## 参见


#### Reference
<a href="T_Cyjb_Text_Token_1">Token(T) 结构</a><br /><a href="Overload_Cyjb_Text_Token_1_Combine">Combine 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />