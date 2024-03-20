# LexerTokenizer(*T*).NextToken 方法 
 

读取输入流中的下一个词法单元并提升输入流的字符位置。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
protected abstract bool NextToken(
	int startState
)
```


#### 参数
&nbsp;<dl><dt>startState</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />DFA 的起始状态。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />词法单元读入是否成功。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerTokenizer_1">LexerTokenizer(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />