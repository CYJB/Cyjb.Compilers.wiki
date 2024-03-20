# LRParser(*T*).Parse 方法 (*T*)
 

使用指定的目标类型分析当前词法单元序列。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public ParserNode<T> Parse(
	T target
)
```


#### 参数
&nbsp;<dl><dt>target</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_LRParser_1">*T*</a><br />目标类型。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_ParserNode_1">ParserNode</a>(<a href="T_Cyjb_Compilers_Parsers_LRParser_1">*T*</a>)<br />语法分析的结果。

#### 实现
<a href="M_Cyjb_Text_ITokenParser_1_Parse_1">ITokenParser(T).Parse(T)</a><br />

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_LRParser_1">LRParser(T) 类</a><br /><a href="Overload_Cyjb_Compilers_Parsers_LRParser_1_Parse">Parse 重载</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />