# MappedTokenizer(*T*) 构造函数 
 

使用指定的词法分析器和位置映射关系初始化 <a href="T_Cyjb_Text_MappedTokenizer_1">MappedTokenizer(T)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.11

## 语法

**C#**<br />
``` C#
public MappedTokenizer(
	ITokenizer<T> tokenizer,
	IEnumerable<Tuple<int, int>> map
)
```


#### 参数
&nbsp;<dl><dt>tokenizer</dt><dd>Type: <a href="T_Cyjb_Text_ITokenizer_1">Cyjb.Text.ITokenizer</a>(<a href="T_Cyjb_Text_MappedTokenizer_1">*T*</a>)<br />要包装的词法分析器。</dd><dt>map</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://learn.microsoft.com/dotnet/api/system.tuple-2" target="_blank" rel="noopener noreferrer">Tuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>, <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>))<br />位置映射关系，会将 <a href="https://learn.microsoft.com/dotnet/api/system.tuple-2.item1#system-tuple-2-item1" target="_blank" rel="noopener noreferrer">Item1</a> 映射为 <a href="https://learn.microsoft.com/dotnet/api/system.tuple-2.item2#system-tuple-2-item2" target="_blank" rel="noopener noreferrer">Item2</a>。未列出的值会根据前一映射关系计算。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Text_MappedTokenizer_1">MappedTokenizer(T) 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />