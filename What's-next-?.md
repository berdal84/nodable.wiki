## The interpreter :
I'm working on an interpreter. This will be usefull to generate nodes at runtime. I'm currently working on the **Lexer** which identify each tokens of an expression.

For now allowed expression are "number", "operation, "number, "operation", "number", etc...
The only allowed operation is "+"

## Example with the expression "10+50+300" :

`>>> 10+50+300`  
`New Node_String : 10+50+300`  
`New Node_Lexer ready to tokenize "10+50+300"`  
`Node_Lexer::tokenize() - START`  
`Node_Lexer::addToken() - "number"   => "10" `  
`Node_Lexer::addToken() - "operator" => "+" `  
`Node_Lexer::addToken() - "number"   => "50" `  
`Node_Lexer::addToken() - "operator" => "+" `  
`Node_Lexer::addToken() - "number"   => "300" `  
`Node_Lexer::tokenize() - DONE !`  
`Node_Lexer::isSyntaxValid() - START`  
`Node_Lexer::isSyntaxValid() - OK`  
`Node_Lexer::buildExecutionTreeAndEvaluate() - START`  
`New Node_Integer : 0`  
`New Node_Integer : 10`  
`New Node_Integer : 0`  
`New Node_Integer : 50`  
`New Node_Integer : 0`  
`New Node_Integer : 300`  
`Node_Integer 0 becomes 300`  
`Node_Add:evaluate(): 50 + 300 = 350`  
`Node_Integer 0 becomes 350`  
`Node_Add:evaluate(): 10 + 350 = 360`  
`Node_Integer 0 becomes 360`  
`Node_Lexer::buildExecutionTreeAndEvaluate() - DONE !`  
`Result: 360`  
`>>> `  

