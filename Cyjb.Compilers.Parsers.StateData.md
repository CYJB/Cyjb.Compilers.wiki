# StateData 结构 #

表示 LR 语法分析器的状态。

**命名空间：** [Cyjb.Compilers.Parsers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	[Serializable]
	public struct StateData : IEquatable<StateData>

**StateData** 结构公开以下成员。

## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Actions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData.Actions)
&nbsp; 
获取 LR 语法分析表的动作。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Gotos](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData.Gotos)
&nbsp; 
获取 LR 语法分析表的转移。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[OriginRules](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData.OriginRules)
&nbsp; 
获取 LR 语法分析器状态包含的原始规则。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [StateData](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData)。
（重写 [ValueType.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/2dts52z7)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(StateData)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData.Equals_StateData)
&nbsp; 
指示当前对象是否等于同一类型的另一个对象。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许对象在“垃圾回收”回收之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData.GetHashCode)
&nbsp; 
用于 [StateData](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData) 类型的哈希函数。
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
[ToString](http://msdn2.microsoft.com/zh-CN/library/wb77sz3h)
&nbsp; 
返回该实例的完全限定类型名。
（继承自 [ValueType](http://msdn2.microsoft.com/zh-CN/library/aey3s293)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData.op_Equality)
&nbsp; 
判断两个 [StateData](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData.op_Inequality)
&nbsp; 
判断两个 [StateData](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers.StateData) 是否不同。


## 请参见 ##

**参考**

 - [Cyjb.Compilers.Parsers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Parsers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
