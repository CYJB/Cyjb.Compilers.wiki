# RegexCharClass 类 #

表示正则表达式的字符类。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Compiler.RegularExpressions.RegexCharClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass)

**命名空间：** [Cyjb.Compiler.RegularExpressions](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions)  
**程序集：**Cyjb.Compiler（在 Cyjb.Compiler.dll 中）

## 语法 ##

	[Serializable]
	public sealed class RegexCharClass

**RegexCharClass** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[RegexCharClass()](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass..ctor_)
&nbsp; 
初始化 [RegexCharClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[RegexCharClass(string)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass..ctor_String)
&nbsp; 
使用给定的字符类初始化 [RegexCharClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CanMerge](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.CanMerge)
&nbsp; 
获取当前字符类是否可以与其他字符类合并。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[DigitClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.DigitClass)
&nbsp; 
获取与任何十进制数字匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EcmaDigitClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.EcmaDigitClass)
&nbsp; 
获取与任何符合 ECMAScript 行为的十进制数字匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EcmaSpaceClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.EcmaSpaceClass)
&nbsp; 
获取与任何符合 ECMAScript 行为的空白匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EcmaWordClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.EcmaWordClass)
&nbsp; 
获取与任何符合 ECMAScript 行为的单词字符匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Negate](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.Negate)
&nbsp; 
获取或设置当前字符类是否是否定。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[NotDigitClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.NotDigitClass)
&nbsp; 
获取不与任何十进制数字匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[NotEcmaDigitClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.NotEcmaDigitClass)
&nbsp; 
获取不与任何符合 ECMAScript 行为的十进制数字匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[NotEcmaSpaceClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.NotEcmaSpaceClass)
&nbsp; 
获取不与任何符合 ECMAScript 行为的空白匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[NotEcmaWordClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.NotEcmaWordClass)
&nbsp; 
获取不与任何符合 ECMAScript 行为的单词字符匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[NotSpaceClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.NotSpaceClass)
&nbsp; 
获取不与任何空白匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[NotWordClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.NotWordClass)
&nbsp; 
获取不与任何单词字符匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[SpaceClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.SpaceClass)
&nbsp; 
获取与任何空白匹配的字符类。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[WordClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.WordClass)
&nbsp; 
获取与任何单词字符匹配的字符类。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddCategoryFromName](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddCategoryFromName)
&nbsp; 
根据名称添加通用 Unicode 类别。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddChar](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddChar)
&nbsp; 
添加指定字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddCharClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddCharClass)
&nbsp; 
添加指定字符类。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddDigit](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddDigit)
&nbsp; 
添加数字字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddLowercase](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddLowercase)
&nbsp; 
将当前字符类所对应的小写字符添加到字符类中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddRange](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddRange)
&nbsp; 
添加特定范围的字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddSpace](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddSpace)
&nbsp; 
添加空白字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddSubtraction](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddSubtraction)
&nbsp; 
添加要排除的字符类。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddUppercase](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddUppercase)
&nbsp; 
将当前字符类所对应的大写字符添加到字符类中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddWord](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.AddWord)
&nbsp; 
添加单词字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CharInClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.CharInClass)
&nbsp; 
返回特定字符是否在字符类内。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ContainsCategory](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.ContainsCategory)
&nbsp; 
返回字符类中时候包含 Unicode 字符分类的定义。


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
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetDescription](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.GetDescription)
&nbsp; 
返回字符类的可读描述。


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

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsEcmaWordChar](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.IsEcmaWordChar)
&nbsp; 
返回特定字符是否是符合 ECMAScript 行为的单词字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsEmpty](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.IsEmpty)
&nbsp; 
返回给定的字符类是否是空字符类。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsMergeable](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.IsMergeable)
&nbsp; 
返回给定的字符类是否是可合并的。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsNegated](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.IsNegated)
&nbsp; 
返回给定的字符类是否是否定的字符类。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsSingleton](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.IsSingleton)
&nbsp; 
返回给定的字符类是否只包含单个字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsSingletonInverse](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.IsSingletonInverse)
&nbsp; 
返回给定的字符类是否只包含单个字符的否定。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsSubtraction](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.IsSubtraction)
&nbsp; 
返回给定的字符类是否包含差集。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsWordChar](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.IsWordChar)
&nbsp; 
返回特定字符是否是单词字符。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Parse](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.Parse)
&nbsp; 
从字符串形式的字符范围获取 [RegexCharClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass) 对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ParsePattern(string)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.ParsePattern_String)
&nbsp; 
从正则表达式的字符类模式获取 [RegexCharClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass) 对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ParsePattern(string, RegexOptions)](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.ParsePattern_String,RegexOptions)
&nbsp; 
从正则表达式的字符类模式获取 [RegexCharClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass) 对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[SingletonChar](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.SingletonChar)
&nbsp; 
返回只含有单个字符的字符类对应的字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.ToString)
&nbsp; 
返回当前对象的字符串形式。
（重写 [Object.ToString()](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToStringClass](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions.RegexCharClass.ToStringClass)
&nbsp; 
返回字符类的字符串表示。


## 请参见 ##

**参考**

 - [Cyjb.Compiler.RegularExpressions 命名空间](https://github.com/CYJB/Cyjb.Compiler/wiki/Cyjb.Compiler.RegularExpressions)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compiler)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
