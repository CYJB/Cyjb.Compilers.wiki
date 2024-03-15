# LexerController(*T*).ExitContext 方法 
 

退出指定上下文。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public void ExitContext(
	string label
)
```


#### 参数
&nbsp;<dl><dt>label</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要退出的上下文的标签。</dd></dl>

## Remarks
如果当前上下文是 *label*，则弹出堆栈顶的上下文用作当前上下文。 否则什么都不做。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerController_1">LexerController(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />