# LexerController(*T*).CreateTokenizeError 方法 
 

创建词法分析错误。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
protected virtual TokenizeError? CreateTokenizeError(
	StringView text,
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span
)
```


#### 参数
&nbsp;<dl><dt>text</dt><dd>Type: StringView<br />未识别的字符串。</dd><dt>span</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />未识别的字符串范围。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_TokenizeError">TokenizeError</a><br />词法分析错误，如果返回 `null` 则不触发错误。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerController_1">LexerController(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />