# ParserData(*T*).GetFollow 方法 
 

返回指定状态的状态相关 FOLLOW 集合。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.1

## 语法

**C#**<br />
``` C#
public IReadOnlySet<T>? GetFollow(
	int state,
	int parentState
)
```


#### 参数
&nbsp;<dl><dt>state</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要检查的状态。</dd><dt>parentState</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />*state* 的父状态。</dd></dl>

#### 返回值
Type: <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlyset-1" target="_blank" rel="noopener noreferrer">IReadOnlySet</a>(<a href="T_Cyjb_Compilers_Parsers_ParserData_1">*T*</a>)<br />指定状态的状态相关 FOLLOW 集合。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserData_1">ParserData(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />