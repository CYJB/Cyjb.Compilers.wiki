# Regex.BitwiseOr 运算符 #

正则表达式的或运算符重载，表示正则表达式的并联。

**命名空间：** [Cyjb.Compilers.RegularExpressions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public static Regex operator | (
		Regex left,
		Regex right
	)


**参数**

*left*  
&nbsp;&nbsp;类型：[Cyjb.Compilers.RegularExpressions.Regex](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)  
&nbsp;&nbsp;要相或的第一个正则表达式。

*right*  
&nbsp;&nbsp;类型：[Cyjb.Compilers.RegularExpressions.Regex](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)  
&nbsp;&nbsp;要相或的第二个正则表达式。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Compilers.RegularExpressions.Regex](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)  
&nbsp;&nbsp;两个正则表达式并联的结果。

## 请参见 ##

**参考**

 - [Regex 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.Regex)
 - [Cyjb.Compilers.RegularExpressions 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
