# ParserController(*T*).TryRecover 方法 
 

尝试从指定的错误状态恢复。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
protected virtual bool TryRecover(
	int state,
	ref Token<T> token
)
```


#### 参数
&nbsp;<dl><dt>state</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />当前状态。</dd><dt>token</dt><dd>Type: <a href="T_Cyjb_Text_Token_1">Cyjb.Text.Token</a>(<a href="T_Cyjb_Compilers_Parsers_ParserController_1">*T*</a>)<br />需要错误恢复的词法单元。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果成功从错误状态恢复，则为 `true`；否则为 `false`。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserController_1">ParserController(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />