# CharClassMap 构造函数 
 

使用指定的范围索引和字符类初始化。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public CharClassMap(
	uint[] indexes,
	int[] charClasses,
	IReadOnlyDictionary<UnicodeCategory, int>? categories = null
)
```


#### 参数
&nbsp;<dl><dt>indexes</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">System.UInt32</a>[]<br />范围索引。</dd><dt>charClasses</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a>[]<br />字符类。</dd><dt>categories (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IReadOnlyDictionary</a>(<a href="https://docs.microsoft.com/dotnet/api/system.globalization.unicodecategory" target="_blank" rel="noopener noreferrer">UnicodeCategory</a>, <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)<br />Unicode 类别对应的字符类。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_CharClassMap">CharClassMap 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />