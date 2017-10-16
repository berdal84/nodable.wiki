I'm working on an interpreter. This will be usefull to generate nodes at runtime. I'm currently working on the **Lexer** which identify each tokens of an expression.

Example:

`>>> 4687 * 10 + 123.01`   
`New Node_String : 4687 * 10 + 123.01`  
`New Node_Lexer ready to tokenize "4687 * 10 + 123.01"`  
`Node_Lexer::addToken() - "number"   => "4687" `  
`Node_Lexer::addToken() - "operator" => "*" `  
`Node_Lexer::addToken() - "number"   => "10" `  
`Node_Lexer::addToken() - "operator" => "+" `  
`Node_Lexer::addToken() - "number"   => "123.01" `  
