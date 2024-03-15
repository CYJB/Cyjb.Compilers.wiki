# Nfa.BuildRegex 方法 
 

使用指定正则表达式构造 NFA，并返回构造结果。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public NfaBuildResult BuildRegex(
	LexRegex regex,
	int symbol
)
```


#### 参数
&nbsp;<dl><dt>regex</dt><dd>Type: <a href="T_Cyjb_Compilers_RegularExpressions_LexRegex">Cyjb.Compilers.RegularExpressions.LexRegex</a><br />使用的正则表达式。</dd><dt>symbol</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />正则表达式关联到的符号。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Compilers_Lexers_NfaBuildResult">NfaBuildResult</a><br />构造结果。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_Nfa">Nfa 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />