# LexerData(*T*).GetSymbols 方法 
 

返回指定状态对应的符号。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public ArraySegment<int> GetSymbols(
	int state
)
```


#### 参数
&nbsp;<dl><dt>state</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />当前状态索引。</dd></dl>

#### 返回值
Type: <a href="https://learn.microsoft.com/dotnet/api/system.arraysegment-1" target="_blank" rel="noopener noreferrer">ArraySegment</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)<br />*state* 对应的符号。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerData_1">LexerData(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />