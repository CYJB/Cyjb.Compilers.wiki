# TerminalData(*T*).Trailing 属性 
 

获取终结符的向前看信息。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public int? Trailing { get; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">Nullable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)

## Remarks
`null` 表示不是向前看符号，正数表示前面长度固定， 负数表示后面长度固定，`0` 表示长度不固定。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_TerminalData_1">TerminalData(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />