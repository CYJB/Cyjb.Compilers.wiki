# ParserNode(*T*) 构造函数 (*T*, TextSpan, LineLocator)
 

使用指定的语法节点信息初始化 <a href="T_Cyjb_Text_ParserNode_1">ParserNode(T)</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb.Compilers.Runtime (in Cyjb.Compilers.Runtime.dll) Version: 1.0.14

## 语法

**C#**<br />
``` C#
public ParserNode(
	T kind,
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span,
	LineLocator? locator = null
)
```


#### 参数
&nbsp;<dl><dt>kind</dt><dd>Type: <a href="T_Cyjb_Text_ParserNode_1">*T*</a><br />语法节点的类型。</dd><dt>span</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />语法节点的范围。</dd><dt>locator (Optional)</dt><dd>Type: LineLocator<br />使用的行定位器。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Text_ParserNode_1">ParserNode(T) 类</a><br /><a href="Overload_Cyjb_Text_ParserNode_1__ctor">ParserNode(T) 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />