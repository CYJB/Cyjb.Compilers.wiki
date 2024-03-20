# Parser(*T*, *TController*).DefineProduction 方法 
 

定义指定的产生式。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public ProductionBuilder<T, TController> DefineProduction(
	T kind,
	params Variant<T, SymbolOptions>[] body
)
```


#### 参数
&nbsp;<dl><dt>kind</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_Parser_2">*T*</a><br />产生式所属的非终结符。</dd><dt>body</dt><dd>Type: Variant(<a href="T_Cyjb_Compilers_Parsers_Parser_2">*T*</a>, <a href="T_Cyjb_Compilers_Parsers_SymbolOptions">SymbolOptions</a>)[]<br />产生式的内容。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Compilers_Parsers_ProductionBuilder_2">ProductionBuilder</a>(<a href="T_Cyjb_Compilers_Parsers_Parser_2">*T*</a>, <a href="T_Cyjb_Compilers_Parsers_Parser_2">*TController*</a>)<br />产生式的构造器。

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_Parser_2">Parser(T, TController) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />