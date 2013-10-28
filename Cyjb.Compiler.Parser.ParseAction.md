# ParseAction 结构 #

表示语法分析器的动作。

**命名空间：** [Cyjb.Compiler.Parser](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	[Serializable]
	public struct ParseAction : IEquatable<ParseAction>

**ParseAction** 结构公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ParseAction(ParseActionType)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction..ctor_ParseActionType)
&nbsp; 
使用指定的分析动作类型初始化 [ParseAction](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction) 结构的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ParseAction(ParseActionType, int)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction..ctor_ParseActionType,Int32)
&nbsp; 
使用指定的分析动作类型和索引初始化 [ParseAction](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction) 结构的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ActionType](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.ActionType)
&nbsp; 
获取语法分析器动作的类型。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Index](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.Index)
&nbsp; 
获取与动作相关联的索引。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [ParseAction](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction)。
（重写 [ValueType.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/2dts52z7)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(ParseAction)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.Equals_ParseAction)
&nbsp; 
指示当前对象是否等于同一类型的另一个对象。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.GetHashCode)
&nbsp; 
用于 [ParseAction](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction) 类型的哈希函数。
（重写 [ValueType.GetHashCode()](http://msdn2.microsoft.com/zh-CN/library/y3509fc2)）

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
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Reduce](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.Reduce)
&nbsp; 
返回表示归约的分析器动作。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Shift](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.Shift)
&nbsp; 
返回表示移入的分析器动作。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.ToString)
&nbsp; 
返回当前对象的字符串表示。
（重写 [ValueType.ToString()](http://msdn2.microsoft.com/zh-CN/library/wb77sz3h)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.op_Equality)
&nbsp; 
判断两个 [ParseAction](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.op_Inequality)
&nbsp; 
判断两个 [ParseAction](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction) 是否不同。


## 字段 ##

![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Accept](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.Accept)
&nbsp; 
获取表示接受的分析器动作。


![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Error](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ParseAction.Error)
&nbsp; 
获取表示错误的分析器动作。


## 请参见 ##

**参考**

 - [Cyjb.Compiler.Parser 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
