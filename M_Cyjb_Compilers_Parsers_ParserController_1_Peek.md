# ParserController(*T*).Peek 方法 
 

读取后续词法单元，但不会提升输入流的位置。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
protected Token<T> Peek(
	int offset = 0
)
```


#### 参数
&nbsp;<dl><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />读取的词法单元偏移。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_Token_1">Token</a>(<a href="T_Cyjb_Compilers_Parsers_ParserController_1">*T*</a>)<br />要读取的词法单元。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_ParserController_1">ParserController(T) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />