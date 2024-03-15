# TerminalData(*T*).UseShortest 属性 
 

获取设置是否使用终结符的最短匹配。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public bool UseShortest { get; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>

## Remarks
默认都会使用正则表达式的最长匹配，允许指定为使用最短匹配， 会在遇到第一个匹配时立即返回结果。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_TerminalData_1">TerminalData(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />