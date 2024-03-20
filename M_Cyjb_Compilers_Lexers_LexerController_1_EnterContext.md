# LexerController(*T*).EnterContext 方法 
 

进入指定上下文。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public void EnterContext(
	string label
)
```


#### 参数
&nbsp;<dl><dt>label</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要进入的上下文的标签。</dd></dl>

## Remarks
如果当前上下文不是 *label*，则将其压入堆栈， 并将 *label* 设置为当前上下文。否则什么都不做。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerController_1">LexerController(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />