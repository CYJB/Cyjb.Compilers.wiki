# ParserData(*T*) 构造函数 
 

使用指定的语法分析器数据初始化 <a href="T_Cyjb_Compilers_Parsers_ParserData_1">ParserData(T)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.1

## 语法

**C#**<br />
``` C#
public ParserData(
	ProductionData<T>[] productions,
	Dictionary<T, int>? startStates,
	ParserStateData<T>[] states,
	Dictionary<T, int> gotoMap,
	int[] gotoNext,
	T[] gotoCheck,
	int[] followNext,
	int[] followCheck
)
```


#### 参数
&nbsp;<dl><dt>productions</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_ProductionData_1">Cyjb.Compilers.Parsers.ProductionData</a>(<a href="T_Cyjb_Compilers_Parsers_ParserData_1">*T*</a>)[]<br />产生式列表。</dd><dt>startStates</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.Dictionary</a>(<a href="T_Cyjb_Compilers_Parsers_ParserData_1">*T*</a>, <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)<br />起始状态集合。</dd><dt>states</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_ParserStateData_1">Cyjb.Compilers.Parsers.ParserStateData</a>(<a href="T_Cyjb_Compilers_Parsers_ParserData_1">*T*</a>)[]<br />状态列表。</dd><dt>gotoMap</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.Dictionary</a>(<a href="T_Cyjb_Compilers_Parsers_ParserData_1">*T*</a>, <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)<br />GOTO 表的起始索引。</dd><dt>gotoNext</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a>[]<br />GOTO 的下一状态。</dd><dt>gotoCheck</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_ParserData_1">*T*</a>[]<br />GOTO 的状态检查。</dd><dt>followNext</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a>[]<br />FOLLOW 的下一状态。</dd><dt>followCheck</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a>[]<br />FOLLOW 的状态检查。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserData_1">ParserData(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />