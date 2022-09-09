# LexerData(*T*) 构造函数 
 

使用指定的词法分析器数据初始化 <a href="T_Cyjb_Compilers_Lexers_LexerData_1">LexerData(T)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public LexerData(
	Dictionary<string, ContextData<T>>? contexts,
	TerminalData<T>[] terminals,
	CharClassMap charClasses,
	DfaStateData[] states,
	int[] next,
	int[] check,
	TrailingType trailingType,
	bool containsBeginningOfLine,
	bool rejectable,
	Type controllerType
)
```


#### 参数
&nbsp;<dl><dt>contexts</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.Dictionary</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, <a href="T_Cyjb_Compilers_Lexers_ContextData_1">ContextData</a>(<a href="T_Cyjb_Compilers_Lexers_LexerData_1">*T*</a>))<br />上下文数据。</dd><dt>terminals</dt><dd>Type: <a href="T_Cyjb_Compilers_Lexers_TerminalData_1">Cyjb.Compilers.Lexers.TerminalData</a>(<a href="T_Cyjb_Compilers_Lexers_LexerData_1">*T*</a>)[]<br />终结符列表。</dd><dt>charClasses</dt><dd>Type: <a href="T_Cyjb_Compilers_Lexers_CharClassMap">Cyjb.Compilers.Lexers.CharClassMap</a><br />字符类的映射。</dd><dt>states</dt><dd>Type: <a href="T_Cyjb_Compilers_Lexers_DfaStateData">Cyjb.Compilers.Lexers.DfaStateData</a>[]<br />DFA 的状态列表。</dd><dt>next</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a>[]<br />下一状态列表。</dd><dt>check</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a>[]<br />状态检查。</dd><dt>trailingType</dt><dd>Type: <a href="T_Cyjb_Compilers_Lexers_TrailingType">Cyjb.Compilers.Lexers.TrailingType</a><br />向前看符号的类型。</dd><dt>containsBeginningOfLine</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否包含行首匹配的规则。</dd><dt>rejectable</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否用到了 Reject 动作。</dd><dt>controllerType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />词法分析控制器的类型。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerData_1">LexerData(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />