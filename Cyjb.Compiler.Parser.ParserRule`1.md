# ParserRule&lt;T&gt; 类 #

表示 LALR 语法分析器的规则。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Compiler.Parser.ParserRule](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1)<[T](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1)>

**命名空间：** [Cyjb.Compiler.Parser](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	[Serializable]
	public sealed class ParserRule<T>

**类型参数**

T : 词法单元标识符的类型，必须是一个枚举类型。

**ParserRule&lt;T&gt;** 类公开以下成员。

## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ActionCount](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1.ActionCount)
&nbsp; 
获取 LR 语法分析表的动作长度。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Conflicts](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1.Conflicts)
&nbsp; 
获取 LR 语法中的冲突列表。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[NonTerminalOffset](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1.NonTerminalOffset)
&nbsp; 
获取非终结符的索引偏移量。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Productions](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1.Productions)
&nbsp; 
获取 LR 语法产生式数据列表。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[States](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1.States)
&nbsp; 
获取 LR 语法分析表的状态列表。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetParser](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParserRule`1.GetParser)
&nbsp; 
返回词法单元分析器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 请参见 ##

**参考**

 - [Cyjb.Compiler.Parser 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
