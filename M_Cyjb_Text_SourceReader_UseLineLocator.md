# SourceReader.UseLineLocator 方法 
 

开启行列定位功能，允许通过 <a href="M_Cyjb_Text_SourceReader_GetPosition">GetPosition(Int32)</a> 获取指定索引的行列位置。 需要在读取字符之前设置。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public SourceReader UseLineLocator(
	int tabSize = 4
)
```


#### 参数
&nbsp;<dl><dt>tabSize (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />Tab 的宽度。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_SourceReader">SourceReader</a><br />当前源读取器。

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />