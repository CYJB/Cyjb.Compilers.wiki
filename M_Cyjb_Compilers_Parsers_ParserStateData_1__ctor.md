# ParserStateData(*T*) 构造函数 
 

使用指定的动作字典和默认动作初始化 <a href="T_Cyjb_Compilers_Parsers_ParserStateData_1">ParserStateData(T)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.1

## 语法

**C#**<br />
``` C#
public ParserStateData(
	IReadOnlyDictionary<T, ParserAction> actions,
	ParserAction defaultAction,
	IReadOnlySet<T> expecting,
	ProductionData<T> recoverProduction,
	int recoverIndex,
	int followBaseIndex
)
```


#### 参数
&nbsp;<dl><dt>actions</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IReadOnlyDictionary</a>(<a href="T_Cyjb_Compilers_Parsers_ParserStateData_1">*T*</a>, <a href="T_Cyjb_Compilers_Parsers_ParserAction">ParserAction</a>)<br />动作字典。</dd><dt>defaultAction</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_ParserAction">Cyjb.Compilers.Parsers.ParserAction</a><br />默认动作。</dd><dt>expecting</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlyset-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IReadOnlySet</a>(<a href="T_Cyjb_Compilers_Parsers_ParserStateData_1">*T*</a>)<br />预期词法单元类型集合。</dd><dt>recoverProduction</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_ProductionData_1">Cyjb.Compilers.Parsers.ProductionData</a>(<a href="T_Cyjb_Compilers_Parsers_ParserStateData_1">*T*</a>)<br />用于状态恢复的产生式。</dd><dt>recoverIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />用于错误恢复的产生式定点。</dd><dt>followBaseIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />用于错误恢复的 FOLLOW 集基索引。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserStateData_1">ParserStateData(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />