# ProductionBuilder(*T*, *TController*).Action 方法 
 

设置当前产生式的动作。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public ProductionBuilder<T, TController> Action(
	Func<TController, Object?> action
)
```


#### 参数
&nbsp;<dl><dt>action</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.func-2" target="_blank" rel="noopener noreferrer">System.Func</a>(<a href="T_Cyjb_Compilers_Parsers_ProductionBuilder_2">*TController*</a>, <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)<br />当前产生式体的动作。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Compilers_Parsers_ProductionBuilder_2">ProductionBuilder</a>(<a href="T_Cyjb_Compilers_Parsers_ProductionBuilder_2">*T*</a>, <a href="T_Cyjb_Compilers_Parsers_ProductionBuilder_2">*TController*</a>)<br />当前产生式。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ProductionBuilder_2">ProductionBuilder(T, TController) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />