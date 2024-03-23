# Nfa.BuildDFA 方法 
 

根据当前的 NFA 构造 DFA，采用子集构造法。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public Dfa BuildDFA(
	int headCnt,
	bool rejectable = false
)
```


#### 参数
&nbsp;<dl><dt>headCnt</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />头节点的个数。</dd><dt>rejectable (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否用到了 Reject 动作。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Compilers_Lexers_Dfa">Dfa</a><br />构造得到的最简 DFA。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_Nfa">Nfa 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />