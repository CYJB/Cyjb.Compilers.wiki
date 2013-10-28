# ProductionData&lt;T&gt; 结构 #

表示语法产生式的数据。

**命名空间：** [Cyjb.Compiler.Parser](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	[Serializable]
	public struct ProductionData<T> : IEquatable<ProductionData<T>>

**类型参数**

T : 词法单元标识符的类型，必须是一个枚举类型。

**ProductionData&lt;T&gt;** 结构公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ProductionData&lt;T&gt;(int, int, Func&lt;ParserController&lt;T&gt;, object&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1..ctor)
&nbsp; 
使用产生式的数据初始化 [ProductionData&lt;T&gt;](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1) 结构的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Action](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.Action)
&nbsp; 
获取产生式对应的动作。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[BodySize](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.BodySize)
&nbsp; 
获取产生式体包含的符号个数。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Head](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.Head)
&nbsp; 
获取产生式头的索引。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(ProductionData&lt;T&gt;)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.Equals_ProductionData{T})
&nbsp; 
指示当前对象是否等于同一类型的另一个对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [ProductionData&lt;T&gt;](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1)。
（重写 [ValueType.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/2dts52z7)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.GetHashCode)
&nbsp; 
用于 [ProductionData&lt;T&gt;](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1) 类型的哈希函数。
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
&nbsp; 
[ToString](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.ToString)
&nbsp; 
返回当前对象的字符串表示形式。
（重写 [ValueType.ToString()](http://msdn2.microsoft.com/zh-CN/library/wb77sz3h)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.op_Equality)
&nbsp; 
判断两个 [ProductionData&lt;T&gt;](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1.op_Inequality)
&nbsp; 
判断两个 [ProductionData&lt;T&gt;](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser.ProductionData`1) 是否不同。


## 请参见 ##

**参考**

 - [Cyjb.Compiler.Parser 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Parser)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
