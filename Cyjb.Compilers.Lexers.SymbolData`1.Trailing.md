# SymbolData&lt;T&gt;.Trailing 属性 #

获取终结符的向前看信息。

**命名空间：** [Cyjb.Compilers.Lexers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public Nullable<int> Trailing { get; set; }

**属性值**

类型：[System.Nullable](http://msdn2.microsoft.com/zh-CN/library/b3h38hb0)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)>  
``null`` 表示不是向前看符号，正数表示前面长度固定，负数表示后面长度固定，``0`` 表示长度不固定。

## 请参见 ##

**参考**

 - [SymbolData&lt;T&gt; 结构](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.SymbolData`1)
 - [Cyjb.Compilers.Lexers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
