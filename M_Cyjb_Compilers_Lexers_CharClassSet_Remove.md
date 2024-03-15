# CharClassSet.Remove 方法 
 

从当前集合中移除特定对象的第一个匹配项。

**Namespace:**&nbsp;<a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.18+0b69d59fd5b673f20dc54b219e34e99c02b9cc72

## 语法

**C#**<br />
``` C#
public override bool Remove(
	CharClass item
)
```


#### 参数
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Cyjb_Compilers_Lexers_CharClass">Cyjb.Compilers.Lexers.CharClass</a><br />要从当前集合中移除的对象。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果已从当前集合中成功移除 *item*，则为 `true`；否则为 `false`。 如果在原始当前集合中没有找到 *item*，该方法也会返回 `false`。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1.remove#system-collections-generic-icollection-1-remove(-0)" target="_blank" rel="noopener noreferrer">ICollection(T).Remove(T)</a><br />

## 参见


#### Reference
<a href="T_Cyjb_Compilers_Lexers_CharClassSet">CharClassSet 类</a><br /><a href="N_Cyjb_Compilers_Lexers">Cyjb.Compilers.Lexers 命名空间</a><br />