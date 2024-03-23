# LexerController(*T*).Candidates 属性 
 

获取当前词法分析器剩余的候选类型。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public IReadOnlySet<T> Candidates { get; }
```


#### 属性值
Type: <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlyset-1" target="_blank" rel="noopener noreferrer">IReadOnlySet</a>(<a href="T_Cyjb_Compilers_Lexers_LexerController_1">*T*</a>)

## Remarks
仅在允许 Reject 动作的词法分析器中，返回剩余的候选类型。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerController_1">LexerController(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />