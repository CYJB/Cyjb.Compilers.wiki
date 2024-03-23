# SourceReader.Mark 方法 
 

标记源文件的当前位置。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public SourceMark Mark()
```


#### 返回值
Type: <a href="T_Cyjb_Text_SourceMark">SourceMark</a><br />位置的标记。

## Remarks
被标记的位置及其之后的字符可以确保能够通过 `ReadBlock` 方法读取。

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />