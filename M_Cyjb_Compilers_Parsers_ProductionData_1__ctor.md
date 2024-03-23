# ProductionData(*T*) 构造函数 
 

使用产生式的数据初始化 <a href="T_Cyjb_Compilers_Parsers_ProductionData_1">ProductionData(T)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public ProductionData(
	int headIndex,
	T head,
	Delegate? action,
	params T[] body
)
```


#### 参数
&nbsp;<dl><dt>headIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />产生式头的索引。</dd><dt>head</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_ProductionData_1">*T*</a><br />产生式头。</dd><dt>action</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">System.Delegate</a><br />产生式对应的动作。</dd><dt>body</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_ProductionData_1">*T*</a>[]<br />产生式体。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ProductionData_1">ProductionData(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />