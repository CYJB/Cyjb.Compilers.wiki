# TerminalData(*T*) 构造函数 
 

使用指定的终结符信息初始化 <a href="T_Cyjb_Compilers_Lexers_TerminalData_1">TerminalData(T)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public TerminalData(
	T? kind = null,
	Object? value = null,
	Delegate? action = null,
	int? trailing = null,
	bool useShortest = false
)
```


#### 参数
&nbsp;<dl><dt>kind (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(<a href="T_Cyjb_Compilers_Lexers_TerminalData_1">*T*</a>)<br />终结符的类型。</dd><dt>value (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />终结符的值。</dd><dt>action (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">System.Delegate</a><br />终结符的动作。</dd><dt>trailing (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)<br />向前看信息。</dd><dt>useShortest (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否使用最短匹配。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_TerminalData_1">TerminalData(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />