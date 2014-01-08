# RegexCharClass.CharInClass 方法 #

返回特定字符是否在字符类内。

**命名空间：** [Cyjb.Compilers.RegularExpressions](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public static bool CharInClass (
		Char ch,
		string set
	)


**参数**

*ch*  
&nbsp;&nbsp;类型：[System.Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s)  
&nbsp;&nbsp;要判断的字符。

*set*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要判断的字符类。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果字符属于字符类，则返回 ``true``；否则返回 ``false``。

## 请参见 ##

**参考**

 - [RegexCharClass 类](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions.RegexCharClass)
 - [Cyjb.Compilers.RegularExpressions 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.RegularExpressions)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
