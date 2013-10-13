# LexerContext 结构 #

表示词法分析器的上下文。

**命名空间：** [Cyjb.Compiler.Lexer](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	public struct LexerContext

**LexerContext** 结构公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[LexerContext(int, string, LexerContextType)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext..ctor)
&nbsp; 
使用上下文的索引、标签和类型初始化 [LexerContext](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext) 结构的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ContextType](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext.ContextType)
&nbsp; 
获取当前上下文的类型。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Label](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext.Label)
&nbsp; 
获取当前上下文的标签。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [LexerContext](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext)。
（重写 [ValueType.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/2dts52z7)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(LexerContext)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext.Equals_LexerContext)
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
[GetHashCode](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext.GetHashCode)
&nbsp; 
用于 [LexerContext](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext) 类型的哈希函数。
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
[ToString](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext.ToString)
&nbsp; 
返回当前对象的字符串表示形式。
（重写 [ValueType.ToString()](http://msdn2.microsoft.com/zh-CN/library/wb77sz3h)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext.op_Equality)
&nbsp; 
判断两个 [LexerContext](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext.op_Inequality)
&nbsp; 
判断两个 [LexerContext](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer.LexerContext) 是否不同。


## 请参见 ##

**参考**

 - [Cyjb.Compiler.Lexer 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.Lexer)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
