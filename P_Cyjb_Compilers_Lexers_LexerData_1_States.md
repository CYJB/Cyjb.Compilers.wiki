# LexerData(*T*).States 属性 
 

获取 DFA 的状态列表。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public int[] States { get; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>[]

## Remarks
假设状态数为 `n`，`n * 4` 为状态的基索引， `n * 4 + 1` 为默认状态，`n * 4 + 2` 为符号的长度， `n * 4 + 3` 为符号的索引。状态数据之后是符号列表，按符号索引排序， 使用负数表示向前看的头状态。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerData_1">LexerData(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />