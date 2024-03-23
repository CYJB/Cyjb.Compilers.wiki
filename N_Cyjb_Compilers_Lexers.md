# Cyjb.Compilers.Lexers 命名空间
 

Cyjb.Compilers.Lexers 命名空间包含与词法分析相关的功能。


## 类
&nbsp;<table><tr><th></th><th>类</th><th>说明</th></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_CharClass">CharClass</a></td><td>
表示一个字符类。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_CharClassMap">CharClassMap</a></td><td>
表示字符类的映射。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_CharClassSet">CharClassSet</a></td><td>
表示自动机中使用的字符类集合。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_ContextData">ContextData</a></td><td>
表示词法分析中上下文的数据。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_Dfa">Dfa</a></td><td>
表示确定有穷自动机（DFA）。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_DfaData">DfaData</a></td><td>
DFA 的数据。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_DfaState">DfaState</a></td><td>
表示确定有穷自动机（DFA）的状态。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_DfaStateData">DfaStateData</a></td><td>
DFA 的状态数据。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")![代码示例](media/CodeExample.png "代码示例")</td><td><a href="T_Cyjb_Compilers_Lexers_Lexer_1">Lexer(T)</a></td><td>
表示词法分析规则。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")![代码示例](media/CodeExample.png "代码示例")</td><td><a href="T_Cyjb_Compilers_Lexers_Lexer_2">Lexer(T, TController)</a></td><td>
提供构造词法分析器的功能。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_LexerController_1">LexerController(T)</a></td><td>
表示词法分析器的控制器。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_LexerData_1">LexerData(T)</a></td><td>
表示词法分析器的数据。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_LexerFactory_1">LexerFactory(T)</a></td><td>
表示词法分析器的工厂。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_LexerFactory_2">LexerFactory(T, TController)</a></td><td>
表示词法分析器的工厂。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_LexerRunner_1">LexerRunner(T)</a></td><td>
词法分析运行器，适合直接在词法分析控制器中执行逻辑而不生成 <a href="T_Cyjb_Text_Token_1">Token(T)</a> 的场景。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_LexerTokenizer_1">LexerTokenizer(T)</a></td><td>
表示词法分析器。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_Nfa">Nfa</a></td><td>
表示不确定有穷自动机（NFA）。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_NfaState">NfaState</a></td><td>
表示不确定有穷自动机（NFA）的状态。</td></tr><tr><td>![公共类](media/pubclass.gif "公共类")</td><td><a href="T_Cyjb_Compilers_Lexers_TerminalData_1">TerminalData(T)</a></td><td>
表示词法分析中终结符的数据。</td></tr></table>

## 结构
&nbsp;<table><tr><th></th><th>结构</th><th>说明</th></tr><tr><td>![公共结构](media/pubstructure.gif "公共结构")</td><td><a href="T_Cyjb_Compilers_Lexers_NfaBuildResult">NfaBuildResult</a></td><td>
NFA 的构造结果。</td></tr></table>

## 接口
&nbsp;<table><tr><th></th><th>接口</th><th>说明</th></tr><tr><td>![公共接口](media/pubinterface.gif "公共接口")</td><td><a href="T_Cyjb_Compilers_Lexers_ILexerFactory_1">ILexerFactory(T)</a></td><td>
表示词法分析器的工厂。</td></tr><tr><td>![公共接口](media/pubinterface.gif "公共接口")</td><td><a href="T_Cyjb_Compilers_Lexers_ITerminalBuilder_2">ITerminalBuilder(T, TController)</a></td><td>
词法分析的终结符构造器。</td></tr></table>

## 枚举
&nbsp;<table><tr><th></th><th>枚举</th><th>说明</th></tr><tr><td>![公共枚举](media/pubenumeration.gif "公共枚举")</td><td><a href="T_Cyjb_Compilers_Lexers_NfaStateType">NfaStateType</a></td><td>
表示 NFA 状态的类型。</td></tr><tr><td>![公共枚举](media/pubenumeration.gif "公共枚举")</td><td><a href="T_Cyjb_Compilers_Lexers_RejectOptions">RejectOptions</a></td><td>
拒绝匹配的选项。</td></tr><tr><td>![公共枚举](media/pubenumeration.gif "公共枚举")</td><td><a href="T_Cyjb_Compilers_Lexers_TrailingType">TrailingType</a></td><td>
向前看符号的类型。</td></tr></table>&nbsp;
