# Parser(*T*, *TController*).DefineAssociativity 方法 
 

定义具有指定结合性的终结符集合，定义越晚优先级越高。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public void DefineAssociativity(
	AssociativeType type,
	params T[] symbols
)
```


#### 参数
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_AssociativeType">Cyjb.Compilers.Parsers.AssociativeType</a><br />终结符集合的结合性。</dd><dt>symbols</dt><dd>Type: <a href="T_Cyjb_Compilers_Parsers_Parser_2">*T*</a>[]<br />具有相同结合性的终结符的集合。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Parsers_Parser_2">Parser(T, TController) 类</a><br /><a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />