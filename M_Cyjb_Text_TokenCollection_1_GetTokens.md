# TokenCollection(*T*).GetTokens 方法 
 

返回指定范围内的所有词法单元。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public IEnumerable<Token<T>> GetTokens(
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span
)
```


#### 参数
&nbsp;<dl><dt>span</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />要检查的词法单元范围。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">IEnumerable</a>(<a href="T_Cyjb_Text_Token_1">Token</a>(<a href="T_Cyjb_Text_TokenCollection_1">*T*</a>))<br />指定范围内的所有词法单元。

## 参见


#### Reference
<a href="T_Cyjb_Text_TokenCollection_1">TokenCollection(T) 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />