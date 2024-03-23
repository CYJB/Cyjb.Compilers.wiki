# Lexer(*T*, *TController*).GetFactory 方法 
 

返回词法分析的工厂。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public ILexerFactory<T> GetFactory(
	bool rejectable = false
)
```


#### 参数
&nbsp;<dl><dt>rejectable (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否用到了 Reject 动作。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Compilers_Lexers_ILexerFactory_1">ILexerFactory</a>(<a href="T_Cyjb_Compilers_Lexers_Lexer_2">*T*</a>)<br />词法分析器的工厂。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_Lexer_2">Lexer(T, TController) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />