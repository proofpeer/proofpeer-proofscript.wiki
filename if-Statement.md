    if <expr> then
      <block-1>
    else
      <block-2>

If `<expr>` evaluates to `true` then `<block-1>` is executed, if it evaluates to `false` then `<block-2>` is executed. Otherwise `if` fails. 

Note that blocks can be empty. Instead of 
 
    if <expr> then
      <block>
    else

you can just write

    if <expr> then
      <block>

An `if` statement can be used as an expression whenever the extent of the expression is explicitly delimited, for example via surrounding brackets.
