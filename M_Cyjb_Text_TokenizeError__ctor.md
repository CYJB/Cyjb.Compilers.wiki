# TokenizeError 构造函数 
 

使用词法分析错误的相关信息初始化 <a href="T_Cyjb_Text_TokenizeError">TokenizeError</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public TokenizeError(
	StringView text,
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span,
	LineLocator? locator
)
```


#### 参数
&nbsp;<dl><dt>text</dt><dd>Type: StringView<br />词法单元的文本。</dd><dt>span</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />词法单元的范围。</dd><dt>locator</dt><dd>Type: LineLocator<br />行定位器。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Text_TokenizeError">TokenizeError 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />