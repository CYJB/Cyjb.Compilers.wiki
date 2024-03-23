# ParserData(*T*).GetExpecting 方法 
 

返回指定状态预期的所有词法单元类型。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public IReadOnlySet<T> GetExpecting(
	int state
)
```


#### 参数
&nbsp;<dl><dt>state</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要检查的状态。</dd></dl>

#### 返回值
Type: <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlyset-1" target="_blank" rel="noopener noreferrer">IReadOnlySet</a>(<a href="T_Cyjb_Compilers_Parsers_ParserData_1">*T*</a>)<br />指定状态预期的所有词法单元类型。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserData_1">ParserData(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />