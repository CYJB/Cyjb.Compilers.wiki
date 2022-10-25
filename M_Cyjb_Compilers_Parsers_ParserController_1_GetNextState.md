# ParserController(*T*).GetNextState 方法 
 

返回在应用指定动作后的状态，但不会改变当前解析状态。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.1

## 语法

**C#**<br />
``` C#
protected int GetNextState(
	ParserAction action
)
```


#### 参数
&nbsp;<dl><dt>action</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_ParserAction">Cyjb.Compilers.Parsers.ParserAction</a><br />要应用的动作。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />应用指定动作后的状态。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserController_1">ParserController(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />