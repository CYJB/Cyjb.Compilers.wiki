# ProductionBuilder(*T*, *TController*) 类
 

表示文法的产生式构造器。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Compilers.Parsers.ProductionBuilder(T, TController)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public sealed class ProductionBuilder<T, TController>
where T : struct, new()
where TController : new(), ParserController<T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd><dt>TController</dt><dd>语法分析控制器的类型。</dd></dl>&nbsp;
The ProductionBuilder(T, TController) type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_ProductionBuilder_2_Action">Action</a></td><td>
设置当前产生式的动作。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Parsers_ProductionBuilder_2_Prec">Prec</a></td><td>
设置当前产生式的优先级与指定的非终结符相同。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#productionbuilder(*t*,-*tcontroller*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Compilers_Parsers">Cyjb.Compilers.Parsers 命名空间</a><br />