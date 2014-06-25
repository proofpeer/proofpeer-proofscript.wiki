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
