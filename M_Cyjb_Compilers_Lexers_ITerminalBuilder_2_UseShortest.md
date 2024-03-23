# ITerminalBuilder(*T*, *TController*).UseShortest 方法 
 

设置使用终结符的最短匹配。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
ITerminalBuilder<T, TController> UseShortest()
```


#### 返回值
Type: <a href="T_Cyjb_Compilers_Lexers_ITerminalBuilder_2">ITerminalBuilder</a>(<a href="T_Cyjb_Compilers_Lexers_ITerminalBuilder_2">*T*</a>, <a href="T_Cyjb_Compilers_Lexers_ITerminalBuilder_2">*TController*</a>)<br />终结符的构造器。

## Remarks
默认都会使用正则表达式的最长匹配，允许指定为使用最短匹配， 会在遇到第一个匹配时立即返回结果。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_ITerminalBuilder_2">ITerminalBuilder(T, TController) 接口</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />