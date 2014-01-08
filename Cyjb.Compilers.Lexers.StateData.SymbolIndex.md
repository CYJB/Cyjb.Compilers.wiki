# StateData.SymbolIndex 属性 #

获取 DFA 状态对应的终结符索引。

**命名空间：** [Cyjb.Compilers.Lexers](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)  
**程序集：**Cyjb.Compilers（在 Cyjb.Compilers.dll 中）

## 语法 ##

	public IList<int> SymbolIndex { get; }

**属性值**

类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)>  
使用大于零，小于终结符数量 [SymbolCount](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.LexerRule`1.SymbolCount) 的数表示终结符索引，使用 [MaxValue](http://msdn2.microsoft.com/zh-CN/library/92chhbf3) - index 表示向前看符号的头节点。

## 请参见 ##

**参考**

 - [StateData 结构](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers.StateData)
 - [Cyjb.Compilers.Lexers 命名空间](https://github.com/CYJB/Cyjb.Compilers/wiki/Cyjb.Compilers.Lexers)

***
[Cyjb 编译类库](https://github.com/CYJB/Cyjb.Compilers)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
