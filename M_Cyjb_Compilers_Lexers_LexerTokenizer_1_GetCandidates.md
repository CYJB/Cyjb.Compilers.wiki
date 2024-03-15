# LexerTokenizer(*T*).GetCandidates 方法 
 

返回指定符号列表中的候选类型。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
protected IEnumerable<T> GetCandidates(
	ArraySegment<int> symbols
)
```


#### 参数
&nbsp;<dl><dt>symbols</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.arraysegment-1" target="_blank" rel="noopener noreferrer">System.ArraySegment</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)<br />要检查的符号列表。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">IEnumerable</a>(<a href="T_Cyjb_Compilers_Lexers_LexerTokenizer_1">*T*</a>)<br />*symbols* 中包含的候选状态。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerTokenizer_1">LexerTokenizer(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />