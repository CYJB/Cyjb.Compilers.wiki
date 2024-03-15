# LexerTokenizer(*T*).GetEnumerator 方法 
 

返回一个循环访问集合的枚举器。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public IEnumerator<Token<T>> GetEnumerator()
```


#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerator-1" target="_blank" rel="noopener noreferrer">IEnumerator</a>(<a href="T_Cyjb_Text_Token_1">Token</a>(<a href="T_Cyjb_Compilers_Lexers_LexerTokenizer_1">*T*</a>))<br />可用于循环访问集合的 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerator-1" target="_blank" rel="noopener noreferrer">IEnumerator(T)</a>。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1.getenumerator#system-collections-generic-ienumerable-1-getenumerator" target="_blank" rel="noopener noreferrer">IEnumerable(T).GetEnumerator()</a><br />

## Remarks
在枚举的时候，<a href="T_Cyjb_Text_ITokenizer_1">ITokenizer(T)</a> 会不断的读出词法单元， 应当总是只使用一个枚举器。在使用多个枚举器时，他们之间会相互干扰，导致枚举值与期望的不同。 如果需要多次枚举，必须将词法单元缓存到数组中，再进行枚举。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_LexerTokenizer_1">LexerTokenizer(T) 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />