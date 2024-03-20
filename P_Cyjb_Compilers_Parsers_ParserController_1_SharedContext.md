# ParserController(*T*).SharedContext 属性 
 

获取或设置共享的上下文对象。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public virtual Object? SharedContext { get; set; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>

## Remarks
可以与外部（例如语法分析器）共享信息， 会在首次调用 <a href="M_Cyjb_Text_ITokenParser_1_Parse">Parse()</a> 前设置。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserController_1">ParserController(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />