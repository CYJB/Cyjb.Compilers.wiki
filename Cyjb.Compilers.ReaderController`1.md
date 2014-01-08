# ReaderController&lt;T&gt; 类 #

表示词法单元读取器的控制器。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Compilers.ReaderController](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1)<[T](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1)>

**命名空间：** [Cyjb.Compilers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public sealed class ReaderController<T>

**类型参数**

T : 词法单元标识符的类型，必须是一个枚举类型。

**ReaderController&lt;T&gt;** 类公开以下成员。

## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Context](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Context)
&nbsp; 
获取当前的上下文标签。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Id](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Id)
&nbsp; 
获取词法单元的标识符。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Source](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Source)
&nbsp; 
获取要扫描的源文件。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Text](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Text)
&nbsp; 
获取词法单元的文本。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Value](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Value)
&nbsp; 
获取词法单元的值。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Accept](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Accept_)
&nbsp; 
接受当前的匹配。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Accept(T)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Accept_T)
&nbsp; 
接受当前的匹配，使用指定的标识符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Accept(T, object)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Accept_T,Object)
&nbsp; 
接受当前的匹配，使用指定的标识符和用户数据。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Accept(T, string, object)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Accept_T,String,Object)
&nbsp; 
接受当前的匹配，使用指定的标识符、文本和用户数据。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Accept(object)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Accept_Object)
&nbsp; 
接受当前的匹配，使用指定的用户数据。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Accept(string, object)](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Accept_String,Object)
&nbsp; 
接受当前的匹配，使用指定的文本和用户数据。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BeginContext](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.BeginContext)
&nbsp; 
将指定标签的上下文设置为当前的上下文。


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
允许对象在“垃圾回收”回收之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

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
[More](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.More)
&nbsp; 
在下次匹配成功时，不替换当前的文本，而是把新的匹配追加在后面。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[PopContext](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.PopContext)
&nbsp; 
弹出堆栈顶的上下文，并把它设置为当前的上下文。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[PushContext](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.PushContext)
&nbsp; 
将当前上下文压入堆栈，并将上下文设置为指定的值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Reject](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.ReaderController`1.Reject)
&nbsp; 
拒绝当前的匹配，并尝试寻找下一个匹配。如果找不到下一个匹配，则会返回错误。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 请参见 ##

**参考**

 - [Cyjb.Compilers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
