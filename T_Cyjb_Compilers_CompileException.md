# CompileException 类
 

表示编译相关的异常。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">System.Exception</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Compilers.CompileException<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Compilers">Cyjb.Compilers</a><br />**Assembly:**&nbsp;Cyjb.Compilers (in Cyjb.Compilers.dll) Version: 1.0.19+9e786ee31736c5e4f4a6dae4132686b7c318b87f

## 语法

**C#**<br />
``` C#
public sealed class CompileException : Exception
```

The CompileException type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Compilers_CompileException__ctor">CompileException</a></td><td>
使用指定的错误消息初始化 CompileException 类的新实例。</td></tr></table>&nbsp;
<a href="#compileexception-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.data#system-exception-data" target="_blank" rel="noopener noreferrer">Data</a></td><td>
Gets a collection of key/value pairs that provide additional user-defined information about the exception.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.helplink#system-exception-helplink" target="_blank" rel="noopener noreferrer">HelpLink</a></td><td>
Gets or sets a link to the help file associated with this exception.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.hresult#system-exception-hresult" target="_blank" rel="noopener noreferrer">HResult</a></td><td>
Gets or sets HRESULT, a coded numerical value that is assigned to a specific exception.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.innerexception#system-exception-innerexception" target="_blank" rel="noopener noreferrer">InnerException</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a> instance that caused the current exception.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.message#system-exception-message" target="_blank" rel="noopener noreferrer">Message</a></td><td>
Gets a message that describes the current exception.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.source#system-exception-source" target="_blank" rel="noopener noreferrer">Source</a></td><td>
Gets or sets the name of the application or the object that causes the error.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.stacktrace#system-exception-stacktrace" target="_blank" rel="noopener noreferrer">StackTrace</a></td><td>
Gets a string representation of the immediate frames on the call stack.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.targetsite#system-exception-targetsite" target="_blank" rel="noopener noreferrer">TargetSite</a></td><td>
Gets the method that throws the current exception.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr></table>&nbsp;
<a href="#compileexception-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.getbaseexception#system-exception-getbaseexception" target="_blank" rel="noopener noreferrer">GetBaseException</a></td><td>
When overridden in a derived class, returns the <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a> that is the root cause of one or more subsequent exceptions.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.getobjectdata#system-exception-getobjectdata(system-runtime-serialization-serializationinfo-system-runtime-serialization-streamingcontext)" target="_blank" rel="noopener noreferrer">GetObjectData</a></td><td>
When overridden in a derived class, sets the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo" target="_blank" rel="noopener noreferrer">SerializationInfo</a> with information about the exception.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.gettype#system-exception-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the runtime type of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.tostring#system-exception-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Creates and returns a string representation of the current exception.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a>。)</td></tr></table>&nbsp;
<a href="#compileexception-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Compilers">Cyjb.Compilers 命名空间</a><br />