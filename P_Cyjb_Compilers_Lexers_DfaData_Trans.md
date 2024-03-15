# DfaData.Trans 属性 
 

获取 DFA 的状态转移。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public int[] Trans { get; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>[]

## Remarks
使用 `trans[i]` 表示 `check`，`trans[i+1]` 表示 `next`。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_DfaData">DfaData 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />