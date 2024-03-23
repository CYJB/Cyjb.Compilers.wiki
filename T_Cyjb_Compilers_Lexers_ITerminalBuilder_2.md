# ITerminalBuilder(*T*, *TController*) 接口
 

词法分析的终结符构造器。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.20+d347ea0351607fb282fdf60a5301f9cccb3ab27e

## 语法

**C#**<br />
``` C#
public interface ITerminalBuilder<T, TController>
where T : struct, new()
where TController : new(), LexerController<T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，一般是一个枚举类型。</dd><dt>TController</dt><dd>词法分析控制器的类型。</dd></dl>&nbsp;
The ITerminalBuilder(T, TController) type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_ITerminalBuilder_2_Action">Action</a></td><td>
设置终结符的动作。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_ITerminalBuilder_2_Context">Context</a></td><td>
设置正则表达式的上下文。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_ITerminalBuilder_2_Kind">Kind</a></td><td>
设置终结符的词法单元类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_ITerminalBuilder_2_UseShortest">UseShortest</a></td><td>
设置使用终结符的最短匹配。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_Lexers_ITerminalBuilder_2_Value">Value</a></td><td>
设置终结符的值。</td></tr></table>&nbsp;
<a href="#iterminalbuilder(*t*,-*tcontroller*)-接口">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />