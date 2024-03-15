# CharClassMap.CharClasses 属性 
 

获取字符类。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public int[] CharClasses { get; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>[]

## Remarks
前 128 个位置表示 ASCII 范围内的字符类，之后为范围索引对应的字符类。 如果值小于 0，表示需要将范围映射到的索引。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_CharClassMap">CharClassMap 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />